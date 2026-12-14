# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- `paddock new --headless` creates a box with no desktop (lowest memory), and `--resolution WxH` sets the desktop size (default 1920x1080). `PADDOCK_DESKTOP_IDLE_MINUTES` sets how long an idle desktop runs before it stops (default 10; `0` never stops it).

### Changed

- The box desktop is off at boot and starts on demand: when the desktop URL is opened, `exec --desktop` runs, or a screenshot is taken. It stops after 10 idle minutes. The XFCE session runs only the window manager, settings daemon and panel. `exec --desktop` and `screenshot` return `409 desktop_disabled` on headless boxes.
- New boxes get a 30-minute idle stop when no `--idle-stop` or `--no-auto-stop` option is given (`paddock-server --default-idle-stop`; `0` disables it). `paddock new --no-auto-stop` turns off both the TTL and idle stop.
- `paddock-browser` (Chrome on amd64) runs with low-memory flags. Docker inside the box stops after 15 idle minutes with no containers and restarts on the next `docker` command.
- Measured on a 2 GB droplet, an idle box with the desktop off uses about 60 MB (about 430 MB before), so a 2 GB host fits several idle or headless boxes.
- The installer enables zram compressed swap (sized to RAM, up to 4 GiB; skip with `PADDOCK_ZRAM=0`), keeps the disk swap file as a fallback, and sets `GOMEMLIMIT` on the server and agent units (`PADDOCK_GOMEMLIMIT_SERVER` and `PADDOCK_GOMEMLIMIT_AGENT` override 256MiB and 128MiB). See the Memory section in `docs/self-hosting.md`.

### Fixed

- The Python SDK sends `env`, `vars`, `secrets` and `secret_files` keys as given. It used to camel-case them like option names, so `env={"API_KEY": "x"}` reached the box as `APIKey`.

## [0.2.1] - 2026-10-28

### Changed

- Site and README now link the CLI release downloads and explain how to install the agent skill.

### Fixed

- Resume and rollback now restore a box's environment variables and secrets. They were missing after a resume because snapshots exclude them on purpose.
- Fresh installs now download the CLI binaries, so `install/cli.sh` works on new servers.

## [0.2.0] - 2026-10-25

### Changed

- Renamed the project from boxes to Paddock: the CLI is `paddock`, the binaries are `paddock-server` and `paddock-agent`, environment variables use the `PADDOCK_` prefix, and host paths moved to `/etc/paddock`, `/var/lib/paddock` and `/run/paddock`.
- New website and docs page at https://tony1908.github.io/paddock/.

## [0.1.0] - 2026-10-25

### Breaking

- **SDK:** `exec.detached` in the TypeScript and Python SDKs now returns a `Command` object (with `processId`, `status`, `logs`, `kill`, and stdin methods) instead of the raw `{processId}` response. Read the ID from `command.processId`.

### Added

- Initial single-VPS open-source release.
- Box tags: key/value `tags` on create, update, and fork, with `boxes list --tag` and `GET /sandboxes?tag=` filters.
- Per-box outbound network policy: `allow-all`, `deny-all`, or an allowlist of domains (including `*.example.com`) and IPv4 CIDRs, plus `denyCidrs` that win over every mode. Changes apply to a running box at once.
- Agent DNS forwarder on the `boxes-net` gateway. Allowed names are forwarded and each returned IPv4 address is opened for that box; other resolvers are blocked.
- Cloud metadata address `169.254.169.254` is blocked for every box.
- Create a box from a git repository (`--git`, with revision, depth, path, and a token from an environment variable) or a `.tar.gz` (`--tarball`), extracted on first boot.
- Detached command control: `boxes logs -f` streams output until exit, `boxes kill --signal`, stdin for detached commands (`stdin: true`), and `boxes ps` to list them.
- `keepSnapshots` (1 to 50, default 5) per box on create and update, and `boxes restore` to roll a box back to one of its own snapshots.
- Image per box with `boxes new --image`.
- Usage totals (`cpuSeconds`, `rxBytes`, `txBytes`, plus a live counter) in `boxes usage` and `GET /sandboxes/{id}/usage`.
- Drives: named persistent volumes mounted under `/mnt` with `--mount DRIVE:PATH[:ro]`, managed with `boxes drive`.
- Per-box Linux users and shared groups (`boxes user`, `boxes group`) and `exec --user`.
- `boxes exec --desktop` runs a command in the box desktop session so GUI apps appear on the desktop, and `boxes screenshot` saves the desktop as a PNG.
- `--help` (or `-h`) on every command, and `boxes help <command>`.
- `INSTALL_KIMI` build argument for the tools image, so it builds where `code.kimi.com` is unreachable.

### Fixed

- Ports 3000, 3001, and 7070 are reserved for `host` because the box uses them for its desktop and boxd (`reserved_port`).
- OpenCode and Codex failures pass the provider's real error through instead of a generic message.
- Activity logs redact only secret-looking `NAME=value` pairs in command previews (for example `TOKEN=`); other values such as `PORT=8080` stay readable.
- `boxes exec` waits for the command inside the box, so output is not cut and the exit code is kept; named users run through `setpriv --init-groups`.
- Setup scripts can read their config, drives are writable, snapshot retention applies on every capture, and DNS allowlist history is kept.
- The CLI `current` box is set only when the server returns a valid box ID.

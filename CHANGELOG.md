# Changelog

## v0.3.2 - 2026-12-20

### Security

- Built with Go 1.27.5, which includes security fixes to the `encoding/json`, `encoding/json/v2`, `mime`, `mime/multipart`, and `net/http` packages.

## v0.3.1 - 2026-11-29

### Security

- Built with Go 1.27.4, which includes security fixes to cgo, the `go` command, the compiler, the linker, and the `net/http` package.

## v0.3.0 - 2026-11-01

### Changed

- The default config path is `$XDG_CONFIG_HOME/devproxy/config.yaml`, falling back to `~/.config/devproxy/config.yaml`. On macOS it was `~/Library/Application Support/devproxy/config.yaml`; move the file there or pass `--config`.

## v0.2.1 - 2026-10-23

### Security

- Built with Go 1.27.3, whose `crypto/x509` rejects the eMudhra intermediate CAs with weak private keys when verifying HTTPS upstreams.

## v0.2.0 - 2026-10-02

### Added

- `--version` prints the version.

### Changed

- Flags take two dashes: `-config` is now `--config`.
- `go install` takes `github.com/yokonao/devproxy/cmd/devproxy@latest`.

## v0.1.2 - 2026-09-26

### Added

- Build provenance attestations for the release archives. See [docs/install.md](docs/install.md).

## v0.1.1 - 2026-09-06

### Changed

- Requires Go 1.27.1 or later.

## v0.1.0 - 2026-09-06

Initial release.

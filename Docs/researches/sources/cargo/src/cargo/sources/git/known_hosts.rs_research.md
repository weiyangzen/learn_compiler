# Research: sources/cargo/src/cargo/sources/git/known_hosts.rs

## Purpose
`known_hosts.rs` provides SSH host key validation for Cargo's git transport. It implements the callback passed to `git2::RemoteCallbacks::certificate_check`, loads known-host entries from OpenSSH-style files plus Cargo config, injects bundled GitHub host keys and bundled revoked keys, and turns validation failures into user-oriented diagnostics.

## Important APIs/data structures
- `certificate_check(...)` is the public entry point used by libgit2 callbacks.
- `KnownHostError` enumerates validation outcomes that need tailored messages: generic check failure, unknown host key, changed key, revoked key, and unsupported `@cert-authority`.
- `KnownHostLocation` tracks where an entry came from: file line, Cargo config value, or Cargo-bundled keys.
- `KnownHost` stores parsed entry data: `patterns`, `key_type`, decoded key bytes, line type, and location.
- `KnownHostLineType` distinguishes ordinary keys, `@cert-authority`, and `@revoked`.
- Static tables `BUNDLED_KEYS` and `BUNDLED_REVOCATIONS` hard-code GitHub trust anchors and revoked keys.

## Control flow
`certificate_check` first passes non-SSH certificates through unchanged. For SSH, it derives the host name, including bracketed `host:port` syntax for nonstandard ports, then calls `check_ssh_known_hosts`. If validation fails with `HostKeyNotFound` and a nonstandard port was used, it retries without the port before producing an error.

`check_ssh_known_hosts` extracts the remote host key bytes and type, loads known-host entries from platform-specific global and user files, appends parseable `net.ssh.known-hosts` config entries, conditionally adds bundled GitHub keys only when the user has not configured that host, and always adds bundled revocations. It then delegates to `check_ssh_known_hosts_loaded`.

`check_ssh_known_hosts_loaded` compares the remote key against all matching entries of the same key type. It tracks:
- accepted matches,
- latent changed-key or unsupported-cert-authority errors,
- same-key/different-host entries for better diagnostics,
- and immediate revocations, which always win.

Hostname matching supports case-insensitive plain names, bracketed host+port patterns, hashed hosts (`|1|...`), comma-separated patterns, negation, and glob matching except for bracketed host+port syntax. File parsing is line-oriented through `load_hostfile_contents` and `parse_known_hosts_line`, ignoring comments and unknown markers.

## Dependencies
- Cargo context and config-value metadata for diagnostics.
- `git2` SSH certificate APIs.
- Base64 and HMAC/SHA1 for hashed known-host entries.
- Glob matching helpers and restricted-name utilities.
- Standard filesystem path handling.

## Integration points
- `with_fetch_options` in `git/utils.rs` wires `certificate_check` into libgit2 fetches.
- `net.ssh.known-hosts` Cargo config is treated as an extra trusted source of entries.
- Bundled GitHub keys make common `github.com` usage work even when OpenSSH files lack those entries.

## Risks
- The module intentionally does not implement full OpenSSH config semantics such as `KnownHostsCommand`, custom file locations, DNS SSHFP, or IP spoofing checks.
- `@cert-authority` entries are detected but unsupported; they become explicit failures if they are the only applicable match.
- The inferred user known-host file location may differ from what a platform's `ssh` CLI actually uses.
- Bundled keys reduce friction but also make Cargo responsible for shipping revocations and updates correctly.

## Test/build signals
This file has substantial unit coverage. Tests exercise parsing, host matching, changed-key detection, revocation precedence, unsupported `@cert-authority` handling, negated globs, bracketed host+port semantics, and hashed hostnames. That makes it one of the better-specified files in this subset.

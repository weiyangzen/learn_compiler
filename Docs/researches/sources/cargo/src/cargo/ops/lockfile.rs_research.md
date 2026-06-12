# Research: sources/cargo/src/cargo/ops/lockfile.rs

## Purpose
This file is the read/serialize/write layer for `Cargo.lock`. It converts between Cargo’s in-memory `Resolve` graph and the lockfile text format, while enforcing lockfile version policy and minimizing unnecessary rewrites.

## Important APIs/Data Structures
- `LOCKFILE_NAME`: canonical filename constant.
- `load_pkg_lockfile(ws)`: parses an existing lockfile into `Resolve`.
- `resolve_to_string(ws, resolve)`: convenience serializer.
- `write_pkg_lockfile(ws, resolve)`: persistence entrypoint that may update lockfile version and returns whether content changed.
- `resolve_to_string_orig`: loads original text and serializes current resolve in one step.
- `serialize_resolve`: emits normalized TOML text from `Resolve`.
- `are_equal_lockfiles`: compares semantic equality when updates are restricted.
- `TomlLockfile`, `ResolveVersion`, `Filesystem`: core supporting types.

## Control Flow
- `load_pkg_lockfile` checks for existence, opens the file with shared-read semantics, reads it to string, parses TOML, then converts schema data into `Resolve`.
- `write_pkg_lockfile` serializes the new resolve and compares it with the old text. If equal, it avoids rewriting.
- It then enforces `--locked`/`--frozen` style constraints through `gctx.locked_flag()`.
- Before writing, it may bump the resolve version to the default for the workspace’s lowest Rust version. It also blocks unstable future lockfile versions unless `-Znext-lockfile-bump` is enabled.
- Finally it creates the lock root if needed and overwrites `Cargo.lock` with exclusive access.
- `serialize_resolve` preserves generated-file header lines, retains additional leading comments, emits package tables, patch tables, metadata, and normalizes trailing blank lines for V2+ lockfiles.

## Dependencies
- Uses resolver encoding/decoding helpers from `crate::core::resolver::encode`.
- Uses `TomlLockfile` schema and plain `toml` tables.
- Depends on workspace/global-context policy such as lowest Rust version and lock update permissions.

## Integration Points
- Called from resolution code after dependency solving.
- Feeds `Resolve` into downstream commands that need deterministic lockfile text.
- Uses Cargo filesystem wrappers, so it participates in Cargo’s file-locking model.

## Risks
- Lockfile equality has two modes: semantic comparison when updates are disallowed, and line comparison otherwise. Formatting-only changes can still force rewrites in the common path.
- Version bumping is coupled to workspace Rust version policy; stale assumptions there can silently rewrite lockfiles.
- The code assumes successful conversion from `Resolve` to TOML via `try_from(resolve).unwrap()`, so invariant breaks would panic.

## Test/Build Signals
- `#[tracing::instrument]` marks load/write/serialize comparison paths for observability.
- User-facing failure messages are explicit for parse, read, write, and `--locked` violations.
- Successful no-op writes are observable through the boolean return value from `write_pkg_lockfile`.

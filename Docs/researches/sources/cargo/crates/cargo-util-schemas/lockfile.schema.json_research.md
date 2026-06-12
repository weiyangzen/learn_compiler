# Research: sources/cargo/crates/cargo-util-schemas/lockfile.schema.json

## Purpose
Defines a JSON Schema for the serialized structure of `Cargo.lock`, including packages, root-package compatibility fields, metadata, and unused patch entries.

## Important APIs/Data Structures
- Root title `TomlLockfile` models top-level fields `version`, `package`, `root`, `metadata`, and `patch`.
- `$defs.TomlLockfileDependency` represents a package entry with `name`, `version`, optional `source`, optional `checksum`, optional transitive dependency list, and optional replacement.
- `$defs.TomlLockfilePackageId` captures package identity with optional version/source used only when disambiguation is needed.
- `$defs.TomlLockfilePatch` models `[[patch.unused]]` entries.

## Control Flow
- Consumers validate a lockfile’s structured representation, not raw TOML text, against this schema.
- Backward compatibility is encoded directly: `version` and `root` are optional/null-capable because older lockfile versions serialized those concepts differently.
- `metadata` remains open-ended string-to-string data to preserve older checksum storage behavior.

## Dependencies
- Uses JSON Schema draft 2020-12 vocabulary and internal `$defs`.

## Integration Points
- Intended to mirror the Rust lockfile types in the `cargo-util-schemas` crate and Cargo’s lockfile reader/writer behavior.
- The schema documents how old and new lockfile versions coexist, which is relevant to tooling that consumes Cargo lockfiles outside Cargo itself.

## Risks
- The schema permits several legacy forms, so validation success does not guarantee a lockfile uses the newest layout.
- Tooling must remember that this schema describes a structured representation; raw TOML ordering/comments are outside scope.

## Test/Build Signals
- The backward-compatibility notes are the main maintenance signal, especially around optional `version`, `root`, and `metadata` semantics.
- Schema validation would catch drift between Cargo’s lockfile serialization and external tooling expectations.

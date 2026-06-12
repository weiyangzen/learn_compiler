# Research: sources/cargo/crates/cargo-util-schemas/src/lockfile.rs
## Purpose
- Defines the serde-facing schema for `Cargo.lock`, including package entries, legacy metadata, unused patches, source IDs, and compact package IDs.

## Important APIs/data structures
- `TomlLockfile` is the top-level lockfile object with optional `version`, `package`, `root`, `metadata`, and `patch`.
- `TomlLockfileDependency` models `[[package]]` or patch entries.
- `TomlLockfileSourceId` stores the original serialized source string plus parsed `SourceKind` and `Url` for ordering and equality.
- `TomlLockfilePackageId` is the compact name/version/source reference used inside dependency lists and replacements.
- Error wrappers `TomlLockfileSourceIdError` and `TomlLockfilePackageIdError` capture parse failures with Cargo-specific messages.

## Control flow
- `TomlLockfileSourceId::new` splits the serialized string on `+`, parses the URL, derives `SourceKind`, and preserves raw sparse URLs differently from other protocols.
- `TomlLockfilePackageId::from_str` tokenizes on spaces, then optionally parses a parenthesized source suffix.
- Serialization for both `TomlLockfileSourceId` and `TomlLockfilePackageId` is custom string-based formatting to match Cargo.lock syntax instead of structured TOML tables.
- Ordering and hashing defer to `SourceKind` plus normalized URL data so lockfile output remains stable.

## Dependencies
- Uses `serde`, `url::Url`, `BTreeMap`, and `FromStr`.
- Reuses `crate::core::{GitReference, SourceKind}` to share source parsing and ordering semantics with package-ID handling.
- Optional schema generation depends on `schemars`.

## Integration points
- This is the low-level contract that Cargo lockfile readers/writers and ecosystem tools depend on for parsing and serialization.
- Source-ID parsing aligns with `SourceKind` and git query parsing in `core/source_kind.rs`.
- Schema snapshot tests tie the Rust types to the checked-in `lockfile.schema.json`.

## Risks
- Source parsing is protocol-sensitive; unsupported or slightly malformed prefixes fail early.
- Ordering and hashing changes would alter lockfile serialization and equality behavior, so subtle refactors are risky.
- `TomlLockfilePackageId::from_str` uses a simple space split and assumes Cargo's serialized format, not arbitrary package strings.

## Test/build signals
- `unstable-schema` has a schema snapshot test.
- Unit tests cover valid and invalid source strings, including git branch/tag/rev parsing and sparse/path/registry cases.
- Build confidence is strongest around serialization/parsing compatibility rather than semantic lock resolution.

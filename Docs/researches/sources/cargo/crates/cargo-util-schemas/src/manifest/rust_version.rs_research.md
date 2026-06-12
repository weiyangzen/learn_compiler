# Research: sources/cargo/crates/cargo-util-schemas/src/manifest/rust_version.rs
## Purpose
- Provides a constrained representation of Cargo `rust-version` / MSRV values that forbids prerelease and build metadata while supporting compatibility checks against a compiler version.

## Important APIs/data structures
- `RustVersion` stores `major`, optional `minor`, and optional `patch`.
- `new`, `to_partial`, and `is_compatible_with` are the core methods.
- `FromStr`, `TryFrom<semver::Version>`, and `TryFrom<PartialVersion>` enforce the allowed subset.
- `RustVersionError` wraps parse and validation failures, distinguishing prerelease/build-metadata rejection from general partial-version parse errors.

## Control flow
- Parsing routes through `PartialVersion`, then `TryFrom<PartialVersion>` strips out unsupported prerelease/build fields.
- `is_compatible_with` converts the MSRV into a caret requirement and compares it against a normalized compiler version with prerelease/build segments removed.
- Serde uses a string-only representation via `UntaggedEnumVisitor`, matching manifest syntax.

## Dependencies
- Built on `crate::core::PartialVersion` and `PartialVersionError`.
- Uses `semver` for concrete versions and compatibility comparison.
- Uses `serde_untagged` and `thiserror`.

## Integration points
- Used by manifest package/workspace structs for `rust-version`.
- Reused by registry index entries in `src/index.rs` for the published `rust_version` field.
- Compatibility helpers are relevant for workspace inheritance and dependency/MSRV checks in higher Cargo layers.

## Risks
- Compatibility is intentionally based on caret semantics after dropping prerelease/build identifiers, which is pragmatic but may not match naive exact-version expectations.
- This type is stricter than `PartialVersion`; callers must not reuse generic version parsing if they need Cargo MSRV semantics.

## Test/build signals
- Unit tests cover compiler compatibility logic, workspace-style compatibility comparisons, and parse-error behavior.
- The tests rely on `snapbox` for exact diagnostics, making user-facing error messages part of the behavioral contract.

# Research: sources/cargo/crates/cargo-util-schemas/src/core/partial_version.rs
## Purpose
- Represents Cargo-friendly partial semantic versions such as `1`, `1.70`, or full semver values, and provides matching/serialization behavior.

## Important APIs/data structures
- `PartialVersion` stores `major`, optional `minor` and `patch`, plus optional `Prerelease` and `BuildMetadata`.
- `to_version` upgrades to `semver::Version` only when minor and patch are present.
- `to_caret_req` converts the partial version into a caret `VersionReq`.
- `matches` checks a concrete `semver::Version`, including build metadata and explicit prerelease opt-in semantics.
- Custom `Serialize`, `Deserialize`, and `FromStr` implementations keep the external representation string-based.

## Control flow
- `FromStr` first attempts full `semver::Version::parse`.
- On failure, it reuses `semver::VersionReq::parse` as a partial-version parser, but only accepts a single implicit-caret comparator and rejects explicit requirement syntax like `^1.43`.
- `matches` performs field-by-field comparison, with a special early return that rejects prerelease targets unless the partial version also carries prerelease data.
- Display and serde paths round-trip through string formatting instead of structured objects.

## Dependencies
- Depends on `semver` for version primitives and comparator parsing.
- Uses `serde_untagged::UntaggedEnumVisitor` for string-only deserialization.
- Uses `thiserror` for narrow parse-error reporting.

## Integration points
- Used by `PackageIdSpec` to accept partially specified versions in package IDs.
- Used by `manifest::RustVersion` as the parsing substrate for minimum-supported-Rust-version values.
- The matching semantics matter wherever Cargo needs to disambiguate versions more strictly than plain semver precedence.

## Risks
- The `VersionReq` parser reuse is intentionally a hack; semver parser behavior changes could alter accepted partial strings.
- Build metadata is matched exactly even though semver precedence ignores it, which is correct for unique package identity but easy for callers to misunderstand.
- Partial versions with prerelease/build support are broader than `RustVersion`, so callers must choose the right abstraction.

## Test/build signals
- Unit tests cover successful prerelease parsing, rejection of caret syntax and wildcards, and expected error messages via `snapbox`.
- The file compiles only if serde string round-tripping and semver conversions remain consistent.

# Research: sources/cargo/src/cargo/version.rs

## Purpose
This module computes and formats the version metadata reported by the Cargo binary. It bridges Cargo's crate version, bootstrap-provided release metadata, optional Git commit information, and optional vendor description text into a single `VersionInfo` value.

## Important APIs/Data Structures
- `CommitInfo`: stores `short_commit_hash`, `commit_hash`, and `commit_date`.
- `VersionInfo`: stores the visible Cargo version, optional release channel, optional commit info, and optional build description.
- `impl Display for VersionInfo`: formats the version string shown to users.
- `version() -> VersionInfo`: collects environment-driven build metadata and synthesizes the final value.

## Control Flow
`version()` first tries `CFG_RELEASE`, the bootstrap-provided version string that keeps Cargo aligned with rustc releases. If that is absent, it falls back to deriving the CLI version from Cargo's own package version by subtracting one from the crate's minor version and preserving the patch version, reflecting Cargo's split between unstable library versioning and stable CLI versioning.

It then gathers optional `CFG_RELEASE_CHANNEL`, Git commit environment variables, and `CFG_VER_DESCRIPTION`. `commit_info` is only constructed when `CARGO_COMMIT_HASH` exists, and the `Display` implementation conditionally appends `(short_hash date)` and a non-empty `(description)` suffix after the base version string.

## Dependencies
- Standard formatting via `std::fmt`.
- Compile-time environment access through `env!` and `option_env!`.

## Integration Points
- Used by `cargo --version` or any code path needing structured Cargo build-version metadata.
- Depends on Rust bootstrap environment variables when Cargo is built inside the Rust tree, but still works standalone from Cargo's own crate metadata.
- The optional description field supports downstream vendor or distribution builds that want extra provenance in version output.

## Risks
- The fallback version calculation assumes the historical lockstep relationship between rustc and Cargo minor versions; if that convention changes, standalone builds could report misleading versions.
- Missing or inconsistent environment variables from bootstrap or downstream packaging can produce partial metadata, especially commit fields.
- `release_channel` is recorded but not printed by `Display`, so callers must explicitly inspect it if channel-specific behavior is needed.

## Test/Build Signals
- There are no inline tests.
- The module is build-environment-sensitive rather than runtime-complex; correctness depends on CI/bootstrap setting the expected environment variables.
- The doc comments explicitly describe the intended versioning contract, which is a maintenance signal for anyone changing Cargo's packaging model.

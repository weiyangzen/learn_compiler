# Research: sources/cargo/crates/build-rs/Cargo.toml

## Purpose
This manifest defines the standalone `build-rs` crate, a semver-governed helper library that wraps Cargo build-script inputs and outputs in typed Rust APIs.

## Important APIs/Data Structures
- Package version is `0.3.5`.
- The only non-std dependency is `unicode-ident`, used for identifier validation.
- Feature `unstable` gates nightly-only experimental APIs.
- Workspace lints are inherited.

## Control Flow
- Consumers depend on this crate from `build.rs` scripts.
- The `unstable` feature toggles additional input accessors and doc annotations in the crate source.

## Dependencies
- Depends on workspace package metadata for MSRV, edition, license, and repository fields.
- Uses `unicode-ident` for validating feature names and cfg identifiers before emitting or reading protocol values.

## Integration Points
- Used directly by `build-rs-test-lib` in this subset.
- Declared as a workspace dependency in the root Cargo manifest for reuse across the repo and publication.

## Risks
- As a published helper crate, its manifest choices carry external compatibility implications unlike most internal tools in this subset.
- The `unstable` feature is explicitly not semver-stable, so consumers must understand the split between stable and nightly-only surface area.

## Test/Build Signals
- Workspace Clippy and test coverage apply.
- End-to-end smoke testing is provided by the neighboring `build-rs-test-lib` crate.

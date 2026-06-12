# Research: sources/cargo/crates/rustfix/Cargo.toml

## Purpose
Defines the `rustfix` crate as a low-level library for applying rustc suggestions. The manifest positions it as a reusable parser-and-rewrite component rather than a CLI.

## Important APIs/Data Structures
The manifest exposes the crate's packaging metadata, published version, and dependency graph. The meaningful structures here are the dependency declarations on `serde`, `serde_json`, and `thiserror`, plus dev-dependencies like `proptest`, `tempfile`, and `snapbox` that explain how the crate is validated.

## Control Flow
There is no runtime flow in the manifest, but it shapes build-time flow by enabling serde derives and pulling in JSON parsing and error-derivation support for the library, while excluding `examples/*` and `tests/*` from the published package.

## Dependencies
Runtime: `serde`, `serde_json`, `thiserror`. Dev/test: `anyhow`, `proptest`, `tempfile`, `snapbox`. Workspace-level edition, rust-version, license, and repository settings tie the crate to the larger Cargo workspace.

## Integration Points
This manifest is the entry point for publishing `rustfix` and for workspace builds/tests that rely on consistent lint settings. The exclusion list shows that examples and fixtures are intended for repository use, not crate consumers.

## Risks
Because the crate is published independently, versioning and dependency compatibility matter even though the source comments describe it as primarily maintained for Cargo. Excluding tests and examples from the package means downstream users cannot rely on bundled fixtures for behavioral reference.

## Test/Build Signals
The presence of `proptest` and `snapbox` signals both fuzz-style and snapshot-style testing. Workspace lint inheritance also indicates this crate is expected to pass the repo's standard lint configuration.

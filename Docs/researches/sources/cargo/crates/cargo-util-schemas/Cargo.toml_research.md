# Research: sources/cargo/crates/cargo-util-schemas/Cargo.toml

## Purpose
Defines the `cargo-util-schemas` crate, which provides Cargo-related deserialization schemas and optionally schema-generation support.

## Important APIs/Data Structures
- Package metadata identifies the crate as schema-focused and pins an MSRV.
- Core dependencies cover semver, serde, toml, URLs, Unicode identifiers, and error handling.
- Feature `unstable-schema` gates optional `schemars` and `serde_json` support for generating JSON Schema artifacts.

## Control Flow
- Cargo uses the manifest to compile the schema/deserialization crate with a lean default dependency set.
- Enabling `unstable-schema` expands the build to include schema generation tooling.

## Dependencies
- Runtime/data model: `jiff`, `semver`, `serde`, `serde-untagged`, `serde-value`, `toml`, `unicode-ident`, `url`, `thiserror`
- Optional schema generation: `schemars`, `serde_json`
- Dev/test: `snapbox`, `serde_json`

## Integration Points
- The sibling JSON schema files are likely generated from or validated against types in this crate.
- The feature flag suggests a split between stable runtime parsing and unstable schema-export workflows.

## Risks
- Optional schema-generation dependencies mean consumers may see significantly different build surfaces depending on feature selection.
- Schema artifacts and Rust types can drift if generation/validation workflows are not kept synchronized.

## Test/Build Signals
- Presence of dev-dependencies and the `unstable-schema` feature indicates schema generation and verification are part of the crate’s build/test story even though the code files were not included here.

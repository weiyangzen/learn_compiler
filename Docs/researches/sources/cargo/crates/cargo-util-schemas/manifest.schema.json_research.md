# Research: sources/cargo/crates/cargo-util-schemas/manifest.schema.json
## Purpose
- Defines the JSON Schema representation of Cargo's `TomlManifest` data model so tools can validate or introspect `Cargo.toml` structure outside the Rust type system.

## Important APIs/data structures
- Top-level object schema exposes Cargo manifest sections such as `package`, `workspace`, `dependencies`, `target`, `profile`, `patch`, and `replace`.
- `$defs` holds reusable schema fragments like `TomlPackage`, `TomlTarget`, `TomlWorkspace`, `TomlProfiles`, `TomlDependency`, and inheritable-field wrappers.
- Nullable and `anyOf` forms mirror Cargo's aliasing and inheritance behavior, for example `package` or `project`, and plain values versus `{ workspace = true }`.

## Control flow
- This file has no runtime control flow; its effective flow is declarative validation.
- Validators start at the top-level manifest object, then descend into `$ref`-linked definitions for nested sections and dependency formats.
- The schema preserves Cargo TOML conventions such as kebab-case field names and accepts both dashed and underscored legacy dependency-table aliases.

## Dependencies
- Tied directly to the Rust types in `src/manifest/mod.rs` and only stays correct if generated from those definitions.
- Uses JSON Schema draft 2020-12 semantics via the `$schema` declaration.

## Integration points
- Consumed by schema-aware editors, validators, and tests that compare generated schema output against this checked-in artifact.
- Serves as the serialized contract for the crate's `unstable-schema` feature.

## Risks
- Because it is generated data, drift from `src/manifest/mod.rs` is the main risk; stale checked-in schema would mislead downstream tools.
- Nullable and aliased fields make the schema broad by design, so semantic validity still depends on higher-level Cargo logic.
- TOML ordering constraints described in Rust docs are not enforceable by JSON Schema alone.

## Test/build signals
- `src/manifest/mod.rs` contains an `unstable-schema` test that regenerates the manifest schema and snapshot-compares it to this file.
- Build relevance is feature-gated: the file matters when schema generation/testing is enabled, not for the crate's default parsing path.

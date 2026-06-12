# Research: sources/cargo/crates/cargo-util-schemas/src/core/mod.rs
## Purpose
- Acts as the public aggregation point for low-level schema helpers shared across manifest, lockfile, and message types.

## Important APIs/data structures
- Declares three submodules: `package_id_spec`, `partial_version`, and `source_kind`.
- Re-exports `PackageIdSpec`, `PackageIdSpecError`, `PartialVersion`, `PartialVersionError`, `GitReference`, and `SourceKind`.

## Control flow
- There is no runtime logic here; the file controls module visibility and the crate's public surface.
- Consumers import common schema primitives through `crate::core` instead of each leaf module.

## Dependencies
- Depends only on the sibling core modules it wires together.
- Indirectly supports higher-level modules like `manifest`, `lockfile`, and `messages`.

## Integration points
- `lockfile.rs` uses `GitReference` and `SourceKind` for parsed source IDs.
- `manifest/rust_version.rs` uses `PartialVersion`.
- `messages.rs` and manifest types use `PackageIdSpec` and validated package naming.

## Risks
- Re-export changes are semver-sensitive because this module is part of the crate's stable low-level API story.
- A missing or renamed re-export would break downstream callers without changing leaf-module behavior.

## Test/build signals
- No direct tests in this file.
- Build signal is structural: if any re-exported module fails to compile, this module fails immediately as the public entry point.

# Research: sources/cargo/crates/cargo-platform/Cargo.toml

## Purpose
Defines the `cargo-platform` crate package metadata and the minimal dependency surface for Cargo's target-platform representation library.

## Important APIs/Data Structures
- Cargo manifest fields declare crate identity (`name`, `version`, `description`, `documentation`) and inherit shared workspace policy for edition, license, rust-version, repository, and lints.
- Dependency surface is intentionally small: `serde_core` is always used, and `serde` is enabled via a `target.'cfg(any())'.dependencies` hack to coordinate version selection with crates still using older `serde`.

## Control Flow
- Cargo reads this manifest during workspace resolution.
- The unconditional `serde_core` dependency supports serialization traits in the library code.
- The `cfg(any())` dependency stanza is never target-selected at runtime; it is used purely to force Cargo’s resolver to consider the workspace `serde` version and avoid version skew.

## Dependencies
- `serde_core.workspace = true`
- `serde.workspace = true` behind `target.'cfg(any())'`
- Workspace-level lint and package metadata inheritance

## Integration Points
- Supports [src/lib.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-platform/src/lib.rs) serialization and deserialization implementations.
- The docs.rs URL and repository metadata connect this crate to external documentation and the Cargo workspace release flow.

## Risks
- The manifest relies on a non-obvious dependency workaround; maintainers unfamiliar with the `cfg(any())` trick could remove it and reintroduce `serde` compatibility conflicts.
- Workspace inheritance means changes in top-level policy can alter this crate without local edits.

## Test/Build Signals
- No crate-local features or build script are defined, so build behavior is mostly driven by source compilation and workspace settings.
- The inline comment documents why `serde v1.0.220+` matters, which is the main maintenance signal for resolver-related failures.

# Research: sources/cargo/src/cargo/ops/mod.rs

## Purpose
This file is the public aggregation layer for Cargo operation modules. It re-exports command-oriented APIs from many submodules and provides one shared helper for publish/package dependency validation.

## Important APIs/Data Structures
- Large `pub use` surface that exposes compile, doc, fetch, install, metadata, fix, registry, resolve, tree, vendor, and related option structs.
- `check_dep_has_version(dep, publish)`: local helper that enforces version requirements on transitive path/git dependencies before packaging or publishing.

## Control Flow
- Most of the file is compile-time wiring: it declares submodules and re-exports selected symbols as the stable internal `ops` namespace.
- The only executable logic is `check_dep_has_version`.
- That helper classifies a dependency as path, git, or neither.
- For path/git dependencies, it errors if the dependency is transitive and has no explicit version requirement, because publish/package stripping will remove the source-specific declaration and rely on a registry version instead.
- Otherwise it returns `Ok(true)` for path/git and `Ok(false)` for non-path/non-git dependencies.

## Dependencies
- Uses `CRATES_IO_DOMAIN` for error text when no alternate registry is specified.
- Reads dependency metadata from `crate::core::Dependency`.
- Pulls together APIs from all `ops::*` submodules.

## Integration Points
- Serves as the namespace that other Cargo command handlers import.
- `check_dep_has_version` is used by packaging/publishing flows to validate manifests before archive/upload work proceeds.

## Risks
- This file is a high-coupling surface: re-export mistakes change internal call sites across many commands.
- `check_dep_has_version` encodes subtle publish/package behavior in one place; if manifest rewriting rules change, this helper must stay synchronized or errors will become misleading.

## Test/Build Signals
- Build failures here are mostly compile-time API drift from submodule signatures or re-export names.
- The helper emits a precise user-facing error message that mentions whether the action is packaging or publishing, which is the main runtime signal from this file.

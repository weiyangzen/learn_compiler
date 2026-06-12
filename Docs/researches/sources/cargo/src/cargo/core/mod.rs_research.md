# Research: sources/cargo/src/cargo/core/mod.rs

## Purpose
This file is the public module hub for `cargo::core`. It defines which core submodules exist and which types are re-exported as the stable internal surface for the rest of Cargo.

## Important APIs/data structures
- Re-exports dependency model items: `Dependency`, `Patch`, `PatchLocation`, `SerializedDependency`.
- Re-exports feature/policy items: `CliUnstable`, `Edition`, `Feature`, `Features`.
- Re-exports manifest items: `EitherManifest`, `VirtualManifest`, `Manifest`, `Target`, `TargetKind`.
- Re-exports package/resolution/source/workspace items: `Package`, `PackageSet`, `PackageId`, `PackageIdSpecQuery`, `Registry`, `Resolve`, `ResolveVersion`, `SourceId`, `FeatureMap`, `FeatureValue`, `Summary`, `Workspace`, `WorkspaceConfig`, `WorkspaceRootConfig`, `MaybePackage`, `find_workspace_root`, `find_workspace_root_with_membership_check`, `resolve_relative_path`.
- Re-exports schema/core shared items from `cargo_util_schemas::core`: `GitReference`, `PackageIdSpec`, `SourceKind`.
- Declares core submodules including `compiler`, `dependency`, `features`, `gc`, `global_cache_tracker`, `manifest`, `package`, `package_id`, `profiles`, `registry`, `resolver`, `summary`, and `workspace`.

## Control flow
There is no runtime control flow here. Its role is compile-time composition: declare submodules, keep some implementation modules private (`package_id_spec`, `source_id`, `workspace`), and flatten selected items into the `crate::core` namespace for downstream code.

## Dependencies
- Directly depends on sibling core modules and `cargo_util_schemas::core` for shared schema types.
- Implicitly couples all downstream `crate::core::*` users to the re-export decisions made here.

## Integration points
- Every file that imports types via `crate::core::...` rather than a deeper module path depends on this re-export layer.
- This file exposes `gc` and `global_cache_tracker` alongside manifest/dependency/resolver types, making them part of the cohesive Cargo core namespace.
- Changing re-exports here can create broad compile fallout without modifying behavior in the underlying implementation files.

## Risks
- Re-export churn can cause widespread refactor cost or accidental API surface changes inside Cargo internals.
- Private-vs-public module decisions here constrain how easily other subsystems can access lower-level implementation details.
- Because the file is minimal, dependency intent is encoded mostly by naming and visibility rather than comments or wrappers.

## Test/build signals
- No tests or runtime logic exist in this file.
- Its small size and pure re-export role make successful compilation the main signal that the module graph remains coherent.

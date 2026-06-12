# Research: sources/cargo/src/cargo/core/workspace.rs

## Purpose
`workspace.rs` is Cargo's central workspace loader and validator. It turns a manifest path plus `GlobalContext` into a `Workspace` that knows the root manifest, loaded packages, member set, resolver behavior, lockfile/build directories, and feature-selection rules used by later `ops`, resolution, and compilation code.

## Important APIs/Data Structures
- `Workspace<'gctx>` stores global state: `current_manifest`, `root_manifest`, `packages`, member/default-member lists, `target_dir`, `build_dir`, resolver knobs, requested lockfile path, and local registry overlays.
- `Packages<'gctx>` is an internal cache mapping manifest paths to `MaybePackage`, avoiding repeated manifest parsing.
- `MaybePackage` abstracts over real `Package` versus `VirtualManifest`, letting root and diagnostic code share accessors like `contents`, `document`, `profiles`, and `unstable_features`.
- `WorkspaceConfig` and `WorkspaceRootConfig` model `[workspace]` metadata, explicit member/default-member globs, exclusions, inheritable fields, and custom metadata.
- Public entry points include `Workspace::new`, `ephemeral`, `reload`, `members_with_features`, `package_registry`, `find_workspace_root`, and `find_workspace_root_with_membership_check`.

## Control Flow
`Workspace::new` builds a default struct, rejects relative manifest paths, discovers the workspace root with `find_root`, resolves target/build directories from config, loads workspace metadata, finds members, configures resolver behavior, and finally validates invariants. Member discovery follows explicit `workspace.members` globs first, then recursively walks path dependencies through `find_path_deps`, skipping excluded entries and path dependencies that belong to another workspace. Validation then checks for duplicate package names, conflicting roots, members pointing at the wrong root, and non-root manifests trying to define root-only settings like `profiles`, `patch`, `replace`, or a conflicting `resolver`.

Feature selection is another large control path. `members_with_features` switches between old and new CLI semantics based on resolver version or virtual-root status. The "new" path filters requested features per selected package and errors on unmatched features with edit-distance suggestions; the "old" path preserves compatibility by mostly applying `--features` to the current package and only honoring `member/feature` syntax for other selected members.

## Dependencies
Key dependencies are `read_manifest` and `ops::read_package` for manifest/package loading, `GlobalContext` and `context::CargoResolverConfig` for config resolution, `PathSource` and `PackageRegistry` for preload/registry setup, `glob` for member expansion, `pathdiff` and `cargo_util::paths` for normalized path handling, and resolver-related types like `ResolveBehavior`, `CliFeatures`, and `FeatureUnification`.

## Integration Points
This file sits on Cargo's startup path. Commands build a `Workspace` early, then use it to decide which packages exist, what the workspace root is, where `Cargo.lock` and `target` live, how feature flags map onto members, and which overlays or patches should affect dependency resolution. Diagnostics code also depends on `Workspace` and `MaybePackage` accessors for manifest contents and rust-version context.

## Risks
The file concentrates subtle filesystem and configuration policy. Root discovery mixes explicit pointers, ancestor scans, exclusion logic, and cached roots, so normalization bugs can misclassify membership. `find_path_deps` can accidentally widen or shrink the workspace if path dependencies or exclusions are interpreted incorrectly. The split old/new CLI feature semantics is another regression risk because backward compatibility depends on preserving surprising historical behavior.

## Test/Build Signals
There are no unit tests in this file, so most correctness signals come from compile-time type coupling and from downstream integration tests that exercise workspace discovery, member validation, resolver settings, and feature selection. The file emits many structured `bail!`/warning paths, which indicates expected behavior is largely enforced through error text and end-to-end command coverage rather than local tests here.

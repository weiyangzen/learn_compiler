# Research: sources/cargo/src/cargo/ops/cargo_add/mod.rs

## Purpose
This module implements the core of `cargo add`. It resolves one or more requested dependency edits into concrete manifest mutations, validates feature and source selections, reuses existing dependency metadata when possible, and writes the updated `Cargo.toml` through Cargo's mutable TOML layer.

## Important APIs/Data Structures
- `AddOptions<'a>` is the top-level command input. It carries the global context, destination package, dependency operations, target dependency table, dry-run flag, and optional MSRV honoring behavior.
- `DepOp` is the user-facing edit description for one dependency. It captures rename, features, optional/public flags, registry/path/git selectors, and git revision selectors.
- `add(workspace, options)` is the entry point. It loads the manifest, resolves every `DepOp`, validates requested features, inserts the generated dependency entries, and persists the manifest unless `dry_run` or `--locked` blocks the write.
- `DependencyUI` wraps the editable TOML dependency model with presentation metadata such as `available_version` and `available_features`, allowing CLI output and feature validation to use the same resolved object.
- Source-selection helpers like `resolve_dependency`, `get_existing_dependency`, `get_latest_dependency`, `select_package`, `infer_package_for_git_source`, `find_workspace_dep`, and `populate_available_features` form the resolution pipeline.

## Control Flow
`add` starts by locating the destination dependency table and parsing the current manifest through `LocalManifest`. It rejects legacy dependency sections before any edit work. It then acquires the package cache lock, locks patches in the package registry, and resolves each `DepOp` with `resolve_dependency`.

`resolve_dependency` normalizes the request based on source kind. Git and path dependencies are resolved first, including branch/tag/rev handling and validation that versions are not mixed with non-registry sources. Plain crate specs are converted directly. The candidate dependency is then merged with CLI flags via `populate_dependency`.

After that, the module tries to reuse prior state. It fuzzy-matches existing manifest entries across hyphen/underscore permutations, preserves source/version information when appropriate, checks workspace dependency inheritance, detects workspace members, reuses public dependency sources when the unstable feature allows it, and otherwise queries the registry for a latest compatible version. MSRV-aware resolution happens in `get_latest_dependency`, which can warn when skipping newer releases that require a newer toolchain.

Once the dependency source is finalized, the code queries metadata and populates the widest compatible feature set. Back in `add`, feature names requested by the user are compared against `available_features`; unknown features trigger a detailed error with edit-distance suggestions and enabled/disabled feature listings. Valid entries are printed, inserted into the target dependency table, and optional dependencies may also create explicit `features.dep = ["dep:name"]` activation for manifests new enough to support namespaced features.

Finally, the module preserves dependency ordering if the original table was sorted, enforces `--locked` by diffing the raw manifest text before writing, and either writes the manifest or emits a dry-run warning.

## Dependencies
- TOML editing depends on `crate::util::toml_mut::{dependency, manifest}` and `toml_edit`.
- Package/source resolution depends on `Workspace`, `PackageRegistry`, `resolve_ws`, `GitSource`, `PathSource`, registry querying, and `QueryKind::Normalized`.
- Feature/MSRV logic depends on `Summary`, `FeatureValue`, `RustVersion`, `PartialVersion`, and Cargo's dependency query machinery.
- User-facing diagnostics depend on `Shell`, style helpers, and edit-distance suggestion utilities.

## Integration Points
- Mutates package manifests through `LocalManifest::insert_into_table`, `gc_dep`, and `write`.
- Consults workspace state for inherited dependencies, workspace members, unstable feature gates, and lock handling.
- Shares resolution policy with Cargo's registry and resolver subsystems rather than implementing source lookup locally.
- Uses cache locking so manifest edits coordinate with package index/download operations.

## Risks
- Source inference is intentionally opinionated; fuzzy translation between hyphens and underscores or between requested and actual package names can surprise callers if they expect exact identity.
- Workspace dependency inheritance has strict override rules. `check_invalid_ws_keys` rejects several combinations late in the pipeline, so CLI flag mixes can fail after initial resolution work.
- Optional dependency feature insertion depends on package `rust-version`; older manifests keep implicit activation behavior, which can produce version-dependent output differences.
- `get_public_dependency` walks the resolved graph to infer a compatible public source; changes in public dependency topology can alter what `cargo add` chooses even when the requested crate name is the same.
- `--locked` is enforced by raw manifest text comparison, so any write-triggering change fails even if semantically small.

## Test/Build Signals
- The module emits rich CLI status lines such as `Adding` and feature tables, which are strong behavioral signals for integration tests.
- Error paths are explicit and human-oriented: unknown features, self-dependency rejection, missing crate names, missing registry packages, ambiguous git packages, and MSRV incompatibilities all produce stable message shapes.
- Dry-run mode exercises almost the full resolution/edit pipeline and ends with `aborting add due to dry run`, making it useful for non-destructive command coverage.
- There are no inline tests in this file; correctness is primarily signaled through resolver interactions, manifest serialization stability, and deterministic warnings/errors.

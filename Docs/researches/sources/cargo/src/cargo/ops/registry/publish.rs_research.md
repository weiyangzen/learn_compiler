# Research: sources/cargo/src/cargo/ops/registry/publish.rs

## Purpose
This file implements `cargo publish`, including package selection, registry validation, unpublished/dependency verification, packaging coordination, upload sequencing for workspace crates, registry confirmation polling, and transmission payload construction.

## Important APIs/Data Structures
- `PublishOpts`: publish configuration including registry, token, verification, package selection, feature flags, and dry-run mode.
- `publish(ws, opts)`: public entrypoint.
- Validation helpers: `verify_unpublished`, `verify_dependencies`, `validate_registry`, `resolve_registry_or_index`.
- Upload helpers: `prepare_transmit`, `transmit`, `poll_one_package`, `wait_for_any_publish_confirmation`.
- Scheduling state: `PublishPlan`, which tracks dependency counts and publish readiness across a package graph.
- Payload types: `NewCrate` and `NewCrateDependency`.

## Control Flow
- `publish` resolves package specs, validates they match workspace members, filters out `publish = false` packages, and chooses whether skipped unpublishable packages are acceptable based on selection mode.
- It resolves the registry target, acquires a registry client, and eagerly validates credentials order by constructing the client before build/package work.
- Under the package-cache lock it checks that target versions are not already published and that dependencies are publishable for the chosen registry.
- It delegates tarball creation and dependency-graph packaging to `ops::cargo_package::package_with_dep_graph`.
- `PublishPlan` topologically schedules uploads. If cycles exist, the command errors before upload.
- Ready packages are uploaded one by one. For non-dry-run uploads the code computes the tarball SHA-256 and requests an operation-scoped auth token.
- After each upload, the package enters a confirmation set. The code may poll the registry until any uploaded dependency becomes queryable so dependents can proceed.
- If confirmation times out before dependents can advance, the command errors; if the timeout happens only after all uploads are done, it exits successfully with warnings.

## Dependencies
- Uses packaging logic from `ops::cargo_package`.
- Uses registry helpers, auth, cache locking, manifest normalization, and workspace package-feature resolution.
- Uses `crates_io` API client types and Cargo progress/reporting utilities.

## Integration Points
- Relies on `check_dep_has_version` from `ops::mod` for manifest validation.
- `prepare_transmit` bridges normalized manifest/package metadata into the crates.io upload schema.
- Workspace publish ordering depends on the dependency graph returned by packaging, not on the raw workspace member list.

## Risks
- Workspace publishing is distributed over upload and later availability polling, so external registry lag can block otherwise valid publish graphs.
- Dry-run mode still performs substantial validation but intentionally downgrades “already exists” to a warning, which can mask future real publish failures.
- The file contains several policy couplings to crates.io behavior, especially around alternate registries and dependency source restrictions.
- Partial publish is possible: some crates may upload before a later timeout or failure stops the plan.

## Test/Build Signals
- Rich shell/report output exists for `Uploading`, `Uploaded`, `Published`, timeout warnings, and cyclic-dependency errors.
- Deterministic seams for tests include publish-plan readiness, registry inference, duplicate-version rejection, and payload shaping in `prepare_transmit`.
- Polling logic exposes observable timeout behavior that should be covered separately from pure upload logic.

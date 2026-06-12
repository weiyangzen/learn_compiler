# Research: sources/cargo/tests/testsuite/pub_priv.rs

## Purpose

This file is Cargo’s integration suite for public versus private dependencies and the unstable `public-dependency` feature. It validates manifest gating, `public = true/false` parsing rules, interaction with the `exported_private_dependencies` lint, warning/error location reporting, workspace restrictions, fingerprint invalidation, renamed dependencies, target-specific dependency tables, and publish-time transitive public dependency behavior.

## Important APIs and Data Structures

- `cargo_test_support::registry::{Dependency, Package}`: Used extensively to publish registry packages whose exported types can appear in public APIs.
- `project()`, `git::new_repo(...)`, and `registry::alt_init()`: Build local workspaces, git-backed fixtures, and alternate registries for source-ambiguity tests.
- `masquerade_as_nightly_cargo(&["public-dependency"])`: Enables nightly-only parsing paths and lint behavior in the harness.
- `with_stderr_data`, `with_status(101)`, `with_stderr_does_not_contain`, `.unordered()`: Assert manifest errors, warnings, and lint spans.

Key data structures and concepts under test:

- Manifest opt-in: `cargo-features = ["public-dependency"]`.
- Dependency attributes: `public = true`, `public = false`, omitted `public`.
- Dependency classes: regular, dev-dependencies, build-dependencies, workspace dependencies, target-specific dependencies.
- Lint outputs: “type from private dependency in public interface” and “struct ... is re-exported”.
- Dependency identity variants: renamed dependencies, duplicate names across registries, workspace inheritance, cfg-target tables.

## Control Flow

The file is organized as a progression from basic gating to more complex location/lint-resolution scenarios:

1. Feature gating and manifest rules:
   - `exported_priv_warning`, `exported_pub_dep`, `requires_nightly_cargo`, `requires_feature`, `pub_dev_dependency`, `pub_dev_dependency_without_feature`, `workspace_pub_disallowed`.
   - These establish when `public` is legal, ignored, or rejected.
2. Allowed target contexts:
   - `allow_priv_in_tests`, `allow_priv_in_benches`, `allow_priv_in_bins`, `allow_priv_in_examples`, `allow_priv_in_custom_build`.
   - These show the lint focuses on public library API surfaces rather than every target kind.
3. Registry and publish integration:
   - `publish_package_with_public_dependency` verifies a package depending publicly on another publicly-exporting package can be consumed cleanly.
4. CLI feature-flag behavior:
   - `verify_mix_cargo_feature_z` and `verify_z_public_dependency` compare manifest opt-in with `-Zpublic-dependency`.
   - `z_public_dependency_invalidates_fingerprint` is a regression test ensuring enabling/disabling the feature affects recompilation/fingerprints correctly.
5. Diagnostic location quality:
   - `manifest_location`, `renamed_dependency`, `duplicate_renamed_dependency`, `dependency_location_in_target_table`, `dependency_location_in_target_table_with_cfg`, `dependency_location_in_workspace`, `relative_display_path`.
   - These validate that Cargo reports the right dependency origin and TOML span when possible, and avoids misleading spans when crate identity is ambiguous.

Each test builds a tiny API surface that publicly references dependency-owned types, then runs `cargo check` in either short or normal message mode to inspect the resulting lint stream.

## Dependencies

- Shared harness imports from `crate::prelude::*`.
- `cargo_test_support::{git, project, registry, str}` and `cargo_test_support::registry::{Dependency, Package}`.
- `crate::utils::cross_compile` plus `cargo_test_support::cross_compile` in target-table location tests.
- Cargo nightly feature gating and rustc’s unstable `exported_private_dependencies` lint behavior.

This file depends on registry setup and cross-compilation helpers more than the other four requested files.

## Integration Points

- Connects Cargo manifest semantics (`public` dependency metadata) to rustc lint outcomes on exported APIs.
- Tests both parsing-time enforcement and compile-time linting, so it spans Cargo frontend validation and compiler invocation behavior.
- Ensures workspace inheritance, target-table resolution, renamed dependencies, and alternate registries preserve accurate dependency provenance in diagnostics.
- Covers incremental behavior by checking that `-Zpublic-dependency` changes fingerprints and forces the right recompilation/warning path.
- Uses publish/consume flows to verify public dependency metadata survives through registry distribution.

## Risks

- The suite is highly diagnostic-text dependent. Span formatting, note wording, or dependency display-path presentation changes can invalidate many assertions.
- Several tests rely on unstable lint semantics and nightly gating; stabilization or lint redesign would require structural updates.
- Cross-target location tests are conditional on cross compilation not being disabled, so their coverage depends on test environment capabilities.
- Ambiguity handling for duplicate renamed dependencies is subtle; changes in crate-identity resolution could alter whether Cargo reports TOML locations.
- Fingerprint invalidation behavior is regression-sensitive: if feature flags are not incorporated into fingerprints, warnings can disappear incorrectly on incremental builds.

## Test and Build Signals

- Positive signals:
  - Private dependencies used in public library APIs trigger warnings when the feature is active.
  - `public = true` on regular dependencies suppresses those warnings for intended public deps.
  - Tests/benches/examples/bins/build scripts are allowed to use private dependencies without library-API warnings.
  - Diagnostic notes point back to the correct manifest entry, including target-specific tables and workspace-relative display paths when unambiguous.
  - Switching `-Zpublic-dependency` on and off changes build behavior in a fingerprint-sensitive way.
- Failure signals:
  - Stable Cargo rejects `cargo-features = ["public-dependency"]`.
  - Nightly Cargo without `-Zpublic-dependency` warns that `public` is being ignored.
  - `public` on `dev-dependencies` is rejected or warned depending on feature activation path.
  - Workspace dependencies themselves cannot be marked public.

This file is the main end-to-end specification for how Cargo exposes, validates, and reports public dependency metadata.

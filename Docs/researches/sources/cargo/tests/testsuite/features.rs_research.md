# Research: sources/cargo/tests/testsuite/features.rs

## Purpose
This file is the broad regression suite for Cargo's legacy `[features]` behavior. It validates manifest parsing, optional dependency semantics, command-line feature selection, feature graph propagation, lockfile inclusion, build caching, warning quality, and error messages for invalid feature syntax or impossible feature requests.

## Important APIs/data structures
- `project()` and chained `.file(...)` calls create synthetic packages, workspaces, binaries, examples, and local dependencies.
- `basic_manifest(...)` supplies compact manifests for helper crates.
- `Package::new(...).publish()` and `Dependency` model registry crates and their features.
- `p.cargo(...)` drives commands such as `check`, `build`, `run`, `tree`, `fetch`, and `test`.
- `.with_status(101)`, `.with_stderr_data(...)`, `.with_stdout_data(...)`, `.with_stderr_contains(...)`, and `.with_stderr_does_not_contain(...)` express the expected diagnostics and outputs.
- `p.change_file(...)`, `p.read_lockfile()`, `p.root().move_into_the_past()`, and `p.process(...)` let tests mutate fixtures, inspect lockfiles, force freshness checks, and run built binaries.

## Control flow
The file is organized as many independent `#[cargo_test]` functions, each targeting one rule or regression. The early section concentrates on manifest validation: missing features, typo suggestions, empty feature names, illegal optional dev-dependencies, required-vs-optional dependency mismatches, and invalid dependency feature requests.

The middle of the file shifts to runtime/build behavior. Tests such as `same_name`, `transitive_features`, `dep_feature_in_cmd_line`, `all_features_flag_enables_all_features`, and the comma-delimited CLI cases verify how features are activated from the command line and propagated through direct dependencies. Several tests use `cargo tree` output to confirm which features are active and how package/feature edges are rendered.

Another cluster covers build-system side effects: `no_feature_doesnt_build`, `default_feature_pulled_in`, `many_features_no_rebuilds`, `everything_in_the_lockfile`, and `no_rebuild_when_frobbing_default_feature` check compilation freshness, rebuild triggers, and lockfile population when optional or transitive dependencies are involved.

The tail of the file focuses on diagnostics and corner cases. It includes warnings for a mistakenly named `default-features` feature, validation of `required-features` entries for examples, newer feature-name syntax restrictions, slash handling, and behavior when a required feature references a target-specific optional dependency that is not active for the selected target.

## Dependencies
- Internal harness: `crate::prelude::*`.
- `cargo_test_support::registry::{Dependency, Package}` for registry-backed scenarios.
- `cargo_test_support::{basic_manifest, project, rustc_host, str}` for fixture creation, host target queries, and output matching.
- Some tests depend on host/platform conditionals in expected output, especially around rebuild diagnostics on Windows MSVC.

## Integration points
- Exercises Cargo manifest parsing for `[features]`, `[dependencies]`, `[dev-dependencies]`, target metadata, and `required-features`.
- Integrates with user-facing commands: `cargo check`, `build`, `run`, `tree`, `fetch`, and `check --examples`.
- Touches workspace behavior via `--workspace`, virtual workspaces, and multi-package feature selection.
- Uses both path dependencies and published dummy-registry crates, so it spans local resolution and registry resolution code paths.
- Validates interaction between CLI parsing and feature graph semantics, especially for forms like `pkg/feature`, repeated `--features`, and `--all-features`.

## Risks
- This file is very broad, so failures can indicate many distinct subsystems; diagnosis depends heavily on test names and stderr snapshots.
- Many tests assert exact diagnostics. Helpful wording changes or formatting shifts could break tests without semantic regressions.
- Some scenarios encode historical or surprising behavior as the expected outcome, such as workspace-wide `--all-features` propagation and non-error handling for some dependency feature forms. That preserves compatibility, but it can also cement unintuitive semantics.
- Platform-specific output branches and timestamp-manipulation logic mean rebuild/freshness tests may be more fragile than pure parser tests.

## Test/build signals
- Parser failures consistently use exit status `101` with detailed manifest or resolver diagnostics.
- Successful resolution/build scenarios assert concrete `cargo tree`, `run`, or `check` output, making the active feature set observable.
- Lockfile tests inspect `Cargo.lock` contents directly to prove dependency inclusion.
- Freshness and rebuild tests rely on `[FRESH]`, `[DIRTY]`, `[COMPILING]`, and binary stdout to confirm Cargo's incremental behavior under changing feature sets.

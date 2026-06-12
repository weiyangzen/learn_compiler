# Research: sources/cargo/tests/testsuite/build_scripts_multiple.rs

## Purpose

Tests for multiple build scripts feature. In practice it is the executable harness for the `build_scripts_multiple.rs` scenario.

## Important APIs/Data Structures

- Local helper/test functions: `build_without_feature_enabled_aborts_with_error`, `basic_empty_project`, `empty_multiple_build_script_project`, `multiple_build_scripts_metadata`, `verify_package_multiple_build_scripts`, `add_git_vendor_config`, `verify_vendor_multiple_build_scripts`, `custom_build_script_first_index_script_failed`, `custom_build_script_second_index_script_failed`, `build_script_with_conflicting_environment_variables`, `build_script_with_conflicting_out_dirs`, `build_script_with_conflicts_reverse_sorted`, and 3 more.
- Test entry points are exposed through `13` `#[cargo_test]` items and `0` plain `#[test]` items.
- Imported support APIs include `crate::prelude::*`, `cargo_test_support::compare::assert_e2e`, `cargo_test_support::git`, `cargo_test_support::publish::validate_crate_contents`, `cargo_test_support::str`, `cargo_test_support::{Project, project}`, `std::fs::File`, `std::env`, and 17 more.
- `cargo_test_support::Project` helpers materialize temporary fixture directories before each command run.

## Control Flow

- The harness programmatically builds a temporary project tree in-process before invoking Cargo commands.
- Assertions are expressed through Cargo test-support builders such as `.with_status`, `.with_stdout_data`, `.with_stderr_data`, or direct Rust assertions.

## Dependencies

- The file depends on Cargo's internal test harness crates such as `crate::prelude` and `cargo_test_support`.

## Integration Points

- The file integrates this scenario into the broader `sources/cargo/tests/testsuite` crate so the Cargo repository can run it as part of its regression suite.

## Risks

- These tests are snapshot-sensitive: benign wording or formatting changes can fail them even when behavior is still acceptable.
- Fixture-driven tests can miss cross-scenario regressions if the checked-in template stops reflecting current Cargo behavior.

## Test/Build Signals

- The file contains 15 function definitions across 881 lines.
- The strongest signals are explicit exit-status assertions, stderr/stdout comparisons, and direct filesystem checks performed by the harness.
- `#[cargo_test]` marks the scenario for Cargo's custom integration-test runner.

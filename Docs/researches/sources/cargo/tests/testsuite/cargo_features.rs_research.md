# Research: sources/cargo/tests/testsuite/cargo_features.rs

## Purpose

This Rust test/support module is scoped to `sources/cargo/tests/testsuite/cargo_features.rs` and is described in-file as: Tests for `cargo-features` definitions..

It defines 13 `#[cargo_test]` case(s), so its main purpose is behavioral verification rather than reusable library logic.

## Important APIs and Data Structures

- Local functions: `feature_required`, `feature_required_dependency`, `unknown_feature`, `wrong_kind_of_feature`, `feature_syntax`, `stable_feature_warns`, `allow_features`, `allow_features_to_rustc`, `allow_features_in_cfg`, `nightly_feature_requires_nightly`, ...
- Key helpers/macros: `crate::prelude::*`, `cargo_test_support::registry::Package`, `project()`, `masquerade_as_nightly_cargo`, `with_stdout_data`, `with_stderr_data`.
- Imported support surfaces center on `crate::prelude::*`, `cargo_test_support::registry::Package`, `cargo_test_support::str`, `cargo_test_support::project`, `registry`.

## Control Flow

The file executes 13 test case(s); each case is discovered through the `#[cargo_test]` attribute by the Cargo testsuite harness.

Negative-path scenarios assert exact exit codes and normalized diagnostics, turning CLI output into the contract under test.

## Dependencies

Primary dependencies are the imported test-support crates and local helpers rather than production Cargo modules directly.

Registry-backed scenarios depend on the synthetic registry machinery in `cargo_test_support::registry` to publish packages and resolve metadata deterministically.

`crate::prelude::*` supplies the test harness conventions, especially the `#[cargo_test]` macro environment and common assertion extensions.

## Integration Points

The file integrates with the broader Cargo testsuite by being compiled and, when applicable, executed under the standard test harness.

## Risks

Snapshot-style assertions are sensitive to user-facing wording, formatting, and platform normalization, so legitimate CLI changes can require coordinated fixture updates.

Registry scenarios encode assumptions about index state and package metadata; subtle resolver or authentication changes can break them in ways that look unrelated to the local test body.

## Test and Build Signals

The presence of 13 `#[cargo_test]` attribute(s) is the strongest build signal: the file is expected to compile into the testsuite and run automatically.

Expected command status is explicitly asserted, so pass/fail behavior is part of the checked contract rather than incidental output.

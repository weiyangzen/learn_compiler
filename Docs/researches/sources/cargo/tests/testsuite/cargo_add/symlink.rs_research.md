# Research: sources/cargo/tests/testsuite/cargo_add/symlink.rs

## Purpose

This file is a Cargo testsuite Rust harness for `cargo_add/symlink.rs`. It constructs a fixture project, runs Cargo under controlled conditions, and asserts on the resulting status codes, diagnostics, or manifest rewrites.

## Important APIs/Data Structures

- Local helper/test functions: `symlink_case`.
- Test entry points are exposed through `1` `#[cargo_test]` items and `0` plain `#[test]` items.
- Imported support APIs include `crate::prelude::*`, `cargo_test_support::project`, `cargo_test_support::registry`, `std::fs`, `std::os::unix::fs::symlink`, `std::os::windows::fs::symlink_file`.
- `cargo_test_support::Project` helpers materialize temporary fixture directories before each command run.

## Control Flow

- The harness programmatically builds a temporary project tree in-process before invoking Cargo commands.
- Assertions are expressed through Cargo test-support builders such as `.with_status`, `.with_stdout_data`, `.with_stderr_data`, or direct Rust assertions.

## Dependencies

- The file depends on Cargo's internal test harness crates such as `crate::prelude` and `cargo_test_support`.
- Dummy registry helpers are part of the dependency surface because the scenario exercises package publication or resolution.
- Related listed fixture files include `sources/cargo/tests/testsuite/cargo_add/mod.rs`.

## Integration Points

- The file integrates this scenario into the broader `sources/cargo/tests/testsuite` crate so the Cargo repository can run it as part of its regression suite.
- Within the `cargo_add` area, this harness verifies that manifest-editing logic preserves formatting and resolves source information correctly.

## Risks

- These tests are snapshot-sensitive: benign wording or formatting changes can fail them even when behavior is still acceptable.
- Fixture-driven tests can miss cross-scenario regressions if the checked-in template stops reflecting current Cargo behavior.
- Conditional compilation and platform-specific ignores indicate that behavior differs across operating systems or filesystems.
- Registry-based fixtures are sensitive to version ordering, index state, and dummy package metadata.

## Test/Build Signals

- The file contains 1 function definitions across 54 lines.
- The strongest signals are explicit exit-status assertions, stderr/stdout comparisons, and direct filesystem checks performed by the harness.
- `#[cargo_test]` marks the scenario for Cargo's custom integration-test runner.

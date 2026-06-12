# Research: sources/cargo/src/bin/cargo/commands/test.rs

## Purpose
This file implements `cargo test`, including target selection, doctest-only mode, no-run behavior, and optimization of target filtering when a specific test name is supplied.

## Important APIs/data structures
The key APIs are `cli()` and `exec`. Important structures are `ops::TestOptions`, `UserIntent::Test`, and compile filters such as `lib_only()` and `all_test_targets()`.

## Control flow
`exec` loads the workspace, creates compile options for test intent, overrides the effective profile to `test`, collects the optional test name and trailing args, then adjusts behavior for `--doc` or name-targeted runs before calling `ops::run_tests`.

## Dependencies
It depends on `cargo::ops`, shared compile-option builders, and standard target/profile/feature parsing from the command prelude. The doctest branch relies on `UserIntent::Doctest` and compile-filter helpers.

## Integration points
This command integrates with Cargo’s generic test backend, doctest generation, workspace package selection, and target filtering. The “if TESTNAME is provided, prefer all test targets instead of the default wider filter” branch is a notable local integration decision.

## Risks
Target-selection semantics are the main risk area: mixing `--doc` with other target selectors is forbidden, `--no-run` is invalid for doctests, and default filter adjustments can change what gets compiled. These user-visible branches are easy to regress.

## Test/build signals
There are no local tests, but the file has several explicit validation branches for incompatible flags. Build/test correctness depends on compile-option construction and faithful delegation to `ops::run_tests`.

# Research: sources/cargo/tests/testsuite/shell_quoting.rs

## Purpose
This file verifies that verbose command lines shown by Cargo quote arguments correctly for terminal reuse, specifically feature cfg arguments on MSYS-like environments.

## Important APIs/Data Structures
- Single test `features_are_quoted`.
- Synthetic package with default and named features.
- Environment override `MSYSTEM=1`.

## Control Flow
The test builds a small package that intentionally fails to compile. It runs `cargo check -v`, then inspects stderr to ensure the printed `rustc` invocation wraps `--cfg 'feature="..."'` arguments in shell-safe single quotes both in the immediate `[RUNNING]` line and in the later process-failure echo.

## Dependencies
- `cargo_test_support::project`.
- `crate::prelude::*` and `cargo_test_support::str`.

## Integration Points
- Targets Cargo’s command-display layer rather than compilation semantics.
- Uses MSYS detection to force a quoting path that differs from plain Unix/Windows output.

## Risks
- Quoting bugs are user-visible and make copied commands fail in shells.
- Environment-specific formatting can regress without affecting core build outcomes, so this targeted test is valuable.

## Test/Build Signals
- Expected build failure with status `101`.
- Key signal is exact quoting of `feature="default"` and `feature="some_feature"` in stderr.

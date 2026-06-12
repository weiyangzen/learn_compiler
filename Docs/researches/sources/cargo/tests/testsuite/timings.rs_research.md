# Research: sources/cargo/tests/testsuite/timings.rs

## Purpose
This file verifies that Cargo accepts `--timings` across multiple high-level commands and emits a timing report artifact. It is a narrow regression test for the command-line feature rather than a deep validation of HTML contents.

## Important APIs/Data Structures
- `Package::new(...).publish()`: seeds the dummy registry with an external dependency so the timing run includes dependency resolution and compilation.
- `project()`: constructs a crate with a library, binary, integration test, and example so `--all-targets` exercises multiple target kinds.
- `Project::cargo(...)` and `Execs` assertions: run commands and validate stderr.
- `str!` snapshot macro: normalizes output for path and elapsed-time placeholders.

## Control Flow
1. Publish `dep` to the dummy registry.
2. Build a fixture project containing several target types.
3. Run `cargo build --all-targets --timings` and assert:
   - registry update/lock/download flow,
   - dependency and root compilation,
   - message that an HTML timing report was saved under `target/cargo-timings/`.
4. Clean the project between runs.
5. Smoke-test `cargo test --timings`, `cargo check --timings`, and `cargo doc --timings` without deep output assertions.

The cleanup between invocations ensures each command can independently generate timing output from a fresh state.

## Dependencies
- `crate::prelude::*`
- `cargo_test_support::project`
- `cargo_test_support::registry::Package`
- `cargo_test_support::str`

## Integration Points
- Exercises Cargo's artifact-reporting path for timing HTML output.
- Confirms `--timings` is wired into multiple subcommands, not only `build`.
- Depends on the dummy registry and target directory layout used by Cargo integration tests.

## Risks
- Only the first `build --all-targets --timings` invocation asserts the timing-report message; later commands are smoke tests and may miss formatting regressions in their output.
- It validates report existence indirectly via stderr, not by opening the produced HTML file.
- Because the file is intentionally small, it will not catch structural regressions inside the report format itself.

## Test/Build Signals
- Positive signal is the emitted line reporting `cargo-timing-[..].html` under `target/cargo-timings`.
- Additional signal comes from successful acceptance of `--timings` on `test`, `check`, and `doc` after a `clean`, showing the flag is broadly plumbed through command entry points.

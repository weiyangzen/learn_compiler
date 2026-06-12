# Research: sources/cargo/tests/testsuite/warn_on_failure.rs

## Purpose
This file tests when build-script warnings should be surfaced to users. The governing rule under test is that warnings from dependency build scripts stay hidden on successful builds and unrelated failures, but are surfaced when that dependency itself fails to compile.

## Important APIs/Data Structures
- `make_lib` publishes a registry crate with a `build.rs` that emits `cargo::warning=...`, writes hidden stdout/stderr noise, and optionally injects bad Rust into the library source.
- `make_upstream` creates a binary depending on that published crate.
- `Package::new`, `project()`, `Project`, and `str![[...]]` provide the fixture and expectation machinery.
- `with_stdout_does_not_contain`, `with_stderr_data`, and `with_status` distinguish visible warnings from suppressed noise.

## Control Flow
- `no_warning_on_success` builds a clean dependency and root crate, asserting the build finishes without surfacing build-script warnings.
- `no_warning_on_bin_failure` breaks only the top-level binary and confirms dependency warnings remain hidden because the dependency compiled successfully.
- `warning_on_lib_failure` breaks the dependency library itself, which should trigger emission of the recorded build-script warnings alongside the compile error.

## Dependencies
- Depends on the Cargo test harness, dummy registry publishing, and Cargo's build-script output capture behavior.
- Uses only a few direct helpers from `cargo_test_support`, plus static warning strings shared across tests.

## Integration Points
- Exercises the handoff between build script execution, output buffering, dependency compilation failure handling, and terminal diagnostic presentation.
- Acts as a regression suite for Cargo's "only show warning context when it helps explain the failure" policy.

## Risks
- The distinction between dependency failure and root failure is subtle; changes in unit scheduling or warning buffering can accidentally over-report or suppress warnings.
- The tests also guard against leaking raw build-script stdout/stderr, so output handling refactors can break them in multiple ways at once.

## Test/Build Signals
- Success is encoded in exact stderr transcripts and the explicit absence of hidden stdout.
- Status `101` is used for compile failures, with warning lines expected only in the dependency-failure case.
- The tests implicitly verify build-script warnings are preserved and replayed in a user-facing format `[WARNING] crate@version: ...`.

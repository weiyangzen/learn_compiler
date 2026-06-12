# Research: sources/cargo/tests/testsuite/progress.rs

## Purpose

This file tests Cargo’s terminal progress-bar configuration under `[term.progress]` in `.cargo/config.toml`. It focuses on config validation and on whether progress output appears or is suppressed under `auto`, `always`, and `never` semantics.

## Important APIs and Data Structures

- `project()` with `.file(".cargo/config.toml", ...)`: Encodes the configuration under test directly in fixture projects.
- `cargo_test_support::registry::Package`: Publishes small dependency graphs so progress output has enough work to become observable.
- `Project::cargo("check")`: All tests drive Cargo through `check`, which is sufficient to trigger downloads/build progress without requiring binary execution.
- Assertion helpers:
  - `with_status(101)` for expected configuration errors,
  - `with_stderr_data(...)` for exact error/progress text,
  - `with_stderr_does_not_contain(...)` for suppression checks.

The effective data model is small:

- `[term.progress]` table with `when` and optional `width`.
- Supported `when` variants: `auto`, `never`, `always`.
- A synthetic dependency count large enough to emit `[BUILDING] ... 4/4 ...` style progress lines.

## Control Flow

The suite splits into validation tests and behavior tests:

1. Validation:
   - `bad_progress_config_unknown_when` rejects an unrecognized `when` variant.
   - `bad_progress_config_missing_width` rejects `when = 'always'` without a required `width`.
   - `plain_string_when_doesnt_work` rejects `term.progress` when given as a string instead of a table.
2. Default handling:
   - `default_progress_is_auto` confirms that specifying only `width` is accepted, implying the default mode remains `auto`.
3. Runtime visibility:
   - `always_shows_progress` seeds three registry dependencies, sets `when = 'always'`, and checks that progress output is printed.
   - `never_progress` uses a similar dependency setup and asserts progress-related download/build lines are absent.

The dependency-building tests share a simple loop that publishes `dep1` through `dep3` and appends them to the manifest text before running `cargo check`.

## Dependencies

- `crate::prelude::*` for the integration-test harness.
- `cargo_test_support::{project, str}` and `cargo_test_support::registry::Package`.
- Cargo config parsing and terminal progress display behavior.

The file has no direct coupling to other test modules beyond the shared harness.

## Integration Points

- Tests the path from `.cargo/config.toml` parsing into Cargo’s terminal UI configuration.
- Confirms config validation happens before the build proceeds.
- Uses registry download/build operations as the integration surface where progress decisions become visible.
- Ensures progress suppression covers both download-related and build-related status lines, not just one phase.

## Risks

- Progress output is inherently presentation-oriented, so status-line wording or formatting changes can break assertions even if semantics remain correct.
- The `auto` case is only lightly covered; the suite validates acceptance more than terminal-detection behavior.
- The `always` case depends on enough work being scheduled to emit a progress bar, so future batching or terse output changes could alter observability.
- Since the tests assert literal config errors, changes in serde/config error wording may require updates.

## Test and Build Signals

- Positive signals:
  - Invalid config shapes fail with explicit parse/configuration errors.
  - `when = 'always'` plus `width` emits `[BUILDING]` progress output.
  - Leaving `when` unspecified while setting `width` succeeds.
- Negative signals:
  - `when = 'never'` must suppress download summaries and build progress lines.
  - Missing `width` for `always` is a hard error.
  - A plain string for `term.progress` is rejected as the wrong type.

This file is a small but strict guardrail around Cargo’s progress-bar config schema and output toggling.

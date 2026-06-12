# Research: sources/cargo/tests/testsuite/build_analysis.rs

## Purpose
This file is a focused regression suite for Cargo’s unstable `-Zbuild-analysis` feature. It verifies that analysis logging is properly gated, that each invocation writes a distinct log file, and that emitted JSON-lines events describe build start metadata, unit timing, section timing, fingerprint/rebuild reasons, unit-graph structure, and dependency-resolution timing.

## Important APIs/Data Structures
- `project()` plus `basic_manifest(...)` creates minimal throwaway workspaces for `check` and `doc` runs.
- `p.cargo(...)` drives Cargo invocations with `.env("CARGO_BUILD_ANALYSIS_ENABLED", "true")`, `.masquerade_as_nightly_cargo(...)`, and optional stderr golden assertions.
- `assert_e2e().eq(...).is_json().against_jsonlines()` is the central verification primitive. It compares log contents structurally as JSON-lines rather than as plain text.
- `log_file(idx)` from `cargo_test_support::paths` resolves the per-invocation analysis log path.
- `get_log(idx: usize) -> String` is the sole local helper; it reads the selected log file with `std::fs::read_to_string`.
- The logs themselves are the key data structure: arrays of event objects with fields such as `reason`, `run_id`, `timestamp`, `index`, `elapsed`, `status`, `cause`, `dependencies`, `package_id`, `mode`, and nested `target` metadata.

## Control Flow
- `gated()` proves config alone is insufficient: Cargo warns and ignores `build.analysis` unless `-Zbuild-analysis` is passed, even when the environment variable enables logging support.
- `one_logfile_per_invocation()` runs Cargo twice and reads `get_log(0)` then `get_log(1)` to verify each execution gets its own persisted output.
- The next cluster validates event content for successful runs. `log_msg_build_started()` checks the initial metadata record, `log_msg_timing_info()` checks `unit-started` / `unit-rmeta-finished` / `unit-finished` sequencing, and the nightly-only section-timings test extends that with `unit-section-started` and `unit-section-finished`.
- Rebuild-reason tests run the same project across multiple invocations. They distinguish `status: "new"` for a fresh build, `status: "dirty"` with a structured `cause` after a source-file change, and `status: "fresh"` when no rebuild occurs.
- The final tests switch to `cargo doc` because it produces a richer unit graph. They assert registration of check/doc/build-script/run-custom-build units and confirm `resolution-started` / `resolution-finished` events are logged.

## Dependencies
- Uses `crate::prelude::*` for the Cargo test macro and command harness.
- Relies on `cargo_test_support::{basic_manifest, project, str}` and the comparison helper `cargo_test_support::compare::assert_e2e`.
- Depends on `cargo_test_support::paths::log_file` and standard-library filesystem reads in `get_log`.
- Nightly-only coverage is expressed through `#[cargo_test(nightly, ...)]` and `.masquerade_as_nightly_cargo(&["build-analysis", ...])`.

## Integration Points
- Integrates with Cargo’s unstable-feature gate machinery by combining the env flag with `-Zbuild-analysis` and optional `-Zsection-timings`.
- Integrates with Cargo’s analysis-log writer: the tests read physical log files instead of only checking terminal output.
- Integrates with fingerprinting and freshness logic by asserting detailed dirty/fresh causality after source mutations.
- Integrates with unit-graph and resolution internals by checking serialized package IDs, target kinds, dependency indices, and build-script nodes generated during `cargo doc`.

## Risks
- The suite is tightly coupled to the schema and ordering of analysis events. Adding fields is usually harmless because placeholders are used, but renaming reasons or reordering emissions will break tests quickly.
- Because JSON assertions rely on log persistence and indexed log paths, any change in file rotation or cleanup policy can invalidate multiple tests at once.
- Rebuild-cause assertions are specific about fingerprint dirtiness details such as `fs-status-outdated` and `stale-item`; these are valuable but brittle against internal diagnostics refactors.
- Coverage is intentionally narrow to `build-analysis`; it will not catch unrelated logging regressions in standard CLI output.

## Test/Build Signals
- Positive signal: valid `check`/`doc` invocations with analysis enabled complete successfully and emit parseable JSON-lines logs.
- Gating signal: absence of `-Zbuild-analysis` yields a warning rather than a hard error, documenting the expected opt-in contract.
- Timing signal: unit lifecycle events and optional section timing events appear with stable `run_id` linkage and elapsed/timestamp metadata.
- Freshness signal: first build logs `status: "new"`, modified sources log `status: "dirty"` plus a nested cause, and unchanged rebuilds log only `status: "fresh"` without execution events.
- Graph signal: doc builds produce richer `unit-registered` events, making this file an effective schema probe for Cargo’s serialized build-analysis model.

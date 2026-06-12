# Research: sources/cargo/src/cargo/core/compiler/timings/mod.rs

## Purpose
This module records build execution timing information and turns it into an HTML report at the end of a Cargo run. It captures unit lifecycle events, section timing events from rustc, and coarse CPU utilization samples.

## Important APIs/data structures
- `Timings<'gctx>`: runtime collector holding start time, active jobs, unit index mapping, CPU samples, and logger access.
- `CompilationSection`: start/end offsets for compiler subphases relative to a unit.
- `UnitData`: serialized record used by the HTML/JS report.
- `SectionTimingEvent` and `SectionTiming`: deserialized rustc `--json=timings` records.
- `finished(...)`: final report emission entry point.

## Control flow
`Timings::new` checks whether a logger exists; without one the module becomes effectively disabled. On enabled runs it captures initial CPU state and clones the `unit_to_index` table from `BuildContext`.

During execution, the job queue calls `unit_start`, `unit_rmeta_finished`, `unit_finished`, and `unit_section_timing`. Each method converts the runtime event into a `LogMessage` keyed by `UnitIndex`, while `active` tracks dirty jobs by `JobId` so later events can be attached to the correct unit.

`record_cpu` is an opportunistic sampler. It rate-limits itself to 100ms, fetches a new CPU state, computes non-idle percentage since the prior sample, and stores `(elapsed_seconds, usage_percent)`.

At the end of the build, `finished` fetches the accumulated logs, prepares a render context through `prepare_context`, injects the captured CPU data and terminal error, writes `cargo-timing-<run_id>.html`, updates the unstamped `cargo-timing.html` link/copy, and emits a shell status message with a hyperlink.

## Dependencies
- `BuildContext`, `BuildRunner`, `Unit`, `UnitIndex`, and job-queue `JobId`.
- `prepare_context` from `crate::ops::cargo_report::timings`.
- CPU state sampling via `crate::util::cpu::State`.
- HTML rendering via sibling module `report`.

## Integration points
- Consumes `LogMessage` infrastructure and the build logger attached to `BuildContext`.
- Depends on rustc emitting timing JSON, which arrives through the compiler driver's stderr handling.
- Writes output to `build_runner.files().timings_dir()`, so it participates in Cargo artifact directory management.

## Risks
- The module is passive when logging is disabled, so callers must not assume timing data always exists.
- CPU sampling failures only log informational messages and silently disable or reduce fidelity.
- Active job tracking ignores fresh units for some events by design; downstream analysis must understand that timing data focuses on dirty work.

## Test/build signals
- `assert!`/`expect` calls around active job insertion and artifact-dir locking encode core invariants.
- The presence of `cargo-timing-<run_id>.html` and `cargo-timing.html` is the main end-to-end signal.
- Shell output labeled `Timing` confirms successful report generation.

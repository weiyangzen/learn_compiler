# Research: sources/cargo/src/cargo/ops/cargo_report/timings.rs

## Purpose
Implements `cargo report timings`, converting a build-analysis session log into an HTML timing report that summarizes unit durations, compilation sections, root requests, and concurrency.

## Important APIs/Data Structures
- `ReportTimingsOptions` carries the target session, output-opening flag, and `GlobalContext`.
- `UnitEntry` is an intermediate accumulator for one unit’s `Target`, `UnitData`, collected sections, and optional rmeta timing.
- `prepare_context` builds a `RenderContext` consumed by the HTML renderer.

## Control Flow
`report_timings` finds the target log, parses it as a stream of `LogMessage` values, builds a render context with `prepare_context`, selects an output directory, writes `cargo-timing-<run_id>.html`, reports the saved path, and optionally opens the file in a browser.

`prepare_context` ingests build-start metadata, unit registrations, fingerprint freshness, start/finish timestamps, rmeta milestones, and named section boundaries. It computes per-unit durations relative to unit start times, aggregates sections with `aggregate_sections`, rounds timing values, derives root requested units and requested target platforms, computes concurrency, and errors if no timing-bearing unit data was found.

## Dependencies
- Build-analysis log schema: `LogMessage`, `FingerprintStatus`, `RunId`.
- Timing renderer stack: `RenderContext`, `UnitData`, `CompilationSection`, `aggregate_sections`, `compute_concurrency`, `write_html`.
- Filesystem helpers and temporary-directory support: `paths`, `TempDir`.

## Integration Points
- Shares log discovery with other `cargo report` commands.
- Writes HTML under `<target>/cargo-timings/` when a workspace is known, otherwise under a temporary directory.
- Can be opened automatically through Cargo’s generic `util::open` helper.

## Risks
- The parser tolerates malformed records by warning and continuing, which can yield a report that looks complete but is missing units or phases.
- Accurate section rendering depends on log ordering and on paired start/finish events; the code warns on inconsistencies but still proceeds.
- Output location changes depending on whether a workspace is available, which matters for automation and tests.

## Test/Build Signals
The command requires timing-capable log messages, not just generic build-analysis records. A saved HTML report path is the main success signal; `prepare_context` explicitly fails with `no timing data found in log` when the session lacks usable timing events.

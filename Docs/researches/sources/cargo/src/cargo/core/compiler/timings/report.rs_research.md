# Research: sources/cargo/src/cargo/core/compiler/timings/report.rs

## Purpose
This file turns normalized timing data into a standalone HTML report with embedded JSON and JavaScript. It also derives higher-level aggregates such as section durations and concurrency curves from per-unit timing records.

## Important APIs/data structures
- `SectionName`, `SectionData`: semantic naming and normalized timing ranges for compiler sections.
- `Concurrency`: time series entries for active, waiting, and inactive units.
- `RenderContext<'a>`: all data needed to render summary tables, pipeline graphs, and timing graphs.
- `write_html(...)`: top-level HTML emitter.
- `compute_concurrency(...)`: reconstructs queue pressure over time.
- `aggregate_sections(...)`: translates raw section events or `.rmeta` timing into displayable sections.
- `round_to_centisecond(...)`: normalization helper used for stable-looking output.

## Control flow
`write_html` writes a static HTML template, summary table, graph containers, unit table, a `DURATION` bootstrap value, serialized `UNIT_DATA`/`CONCURRENCY_DATA`/`CPU_USAGE`, and then inlines `timings.js`.

`write_summary_table` formats build metadata such as roots, profile, fresh/dirty counts, max concurrency, total time, rustc version, requested targets, and any fatal error string. `write_unit_table` sorts units by descending duration, infers which section columns are present, and renders section percentages alongside unit feature lists.

`compute_concurrency` reconstructs dependency readiness from `unblocked_units` and `unblocked_rmeta_units`. It assigns each unit a readiness timestamp based either on the full completion time of the blocker or the end of that blocker's frontend section, then emits ordered state transitions for inactive, waiting, and active counts.

`aggregate_sections` has three modes: use detailed rustc section timings when present, synthesize `Frontend`/`Codegen` from `.rmeta` timing when only that split exists, or return `None` when only total durations are known. It also creates a trailing `Other` section if the last explicit phase ends before total unit end time.

## Dependencies
- Timing-domain types `CompilationSection` and `UnitData` from `timings::mod`.
- `IndexMap`, `serde_json`, and standard formatting/writing utilities.
- Embedded assets via `include_str!("timings.js")`.

## Integration points
- Receives already-normalized log-derived data from `prepare_context`.
- Supplies the exact JSON schema that `timings.js` expects.
- Couples styling, tables, and graph semantics in one generated document, so frontend changes here must stay aligned with the JS renderer.

## Risks
- `write_unit_table` chooses section headers from the first unit that has section data; heterogeneous section sets still render, but the column contract is implicit.
- `compute_concurrency` assumes a single unblocking source per unit and asserts that duplicates do not occur.
- The HTML template hardcodes both light and dark theme tokens and large embedded strings, making frontend regressions easy to introduce without compilation failures.

## Test/build signals
- Output is deterministic enough for snapshot-oriented checks because unit ordering and section rounding are explicit.
- Assertions in `compute_concurrency` catch invalid duplicate unblock edges.
- The embedded `DURATION`, JSON payloads, and section labels are direct build artifacts that downstream JS rendering depends on.

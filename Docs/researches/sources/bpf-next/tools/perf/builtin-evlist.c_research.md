# Research: sources/bpf-next/tools/perf/builtin-evlist.c

Source group: `group-004441-a214a0daa8d2`
Grouped report: `Docs/researches/groups/group-004441-a214a0daa8d2_research.md`

## `sources/bpf-next/tools/perf/builtin-evlist.c`
- Purpose: implements `perf evlist`, a lightweight inspector for event selectors stored in a `perf.data` file.
- Important symbols/config:
  - `__cmd_evlist()` opens a `perf_session`, iterates `session->evlist`, and prints each selector with `evsel__fprintf()`.
  - `struct perf_attr_details details` is populated from CLI flags like `--freq`, `--verbose`, `--group`, and `--trace-fields`.
  - `process_header_feature()` sets global `session_done` for pipe-mode processing.
- Dependencies/integration:
  - Uses `perf_session__new()`/`perf_session__process_events()` for reading file or pipe input.
  - Delegates most rendering to `util/evsel_fprintf`.
  - Detects tracepoints (`PERF_TYPE_TRACEPOINT`) and grouped events (`!evsel__is_group_leader`) to print usage tips.
- Risks:
  - Very thin wrapper; correctness depends almost entirely on `perf_session` parsing and `evsel__fprintf`.
  - Option compatibility is enforced only for `--group` vs `--verbose/--freq`.
- Study notes:
  - Good entry point for understanding how perf commands open a session and walk `evlist` without full sample processing.
  - Pipe handling is special-cased: attributes/features are processed from the stream because there is no full header-backed file.

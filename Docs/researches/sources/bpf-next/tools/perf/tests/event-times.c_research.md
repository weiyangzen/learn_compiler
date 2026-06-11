# Research: sources/bpf-next/tools/perf/tests/event-times.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/event-times.c`
- Purpose: verifies that `time_enabled` and `time_running` are equal for several event-attachment modes.
- Important symbols/config: multiple `attach__*` helpers cover exec-enabled, current-thread enabled/disabled, and CPU enabled/disabled attachment; `test_times()` reads back `perf_counts_values`.
- Dependencies/integration: uses `cpu-clock:u`, `evlist`, `evsel`, workload spawning, and per-thread/per-cpu open helpers.
- Risks/study notes: `detach__disable()` currently calls `evsel__enable()` instead of a disable helper, which looks suspicious relative to its name and intent; some CPU-wide cases can legitimately skip on `-EACCES`.

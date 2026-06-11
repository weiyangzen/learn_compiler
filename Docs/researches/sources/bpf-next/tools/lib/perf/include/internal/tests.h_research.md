# Research: sources/bpf-next/tools/lib/perf/include/internal/tests.h

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/include/internal/tests.h`
- Purpose: tiny test harness helpers for libperf tests.
- Important symbols: globals `tests_failed`, `tests_verbose`, `get_verbose()`, macros `__T_START`, `__T_END`, `__T`, `__T_VERBOSE`.
- Dependencies: `getopt`, stdio, process-global `optind`.
- Integration role: standardizes per-test startup, verbosity, assertion reporting, and exit-state accounting.
- Study notes: `get_verbose()` resets `optind = 1`, so tests can reparse argv; `__T` aborts current test function immediately on first failure.

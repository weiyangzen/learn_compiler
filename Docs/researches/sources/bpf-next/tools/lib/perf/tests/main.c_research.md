# Research: sources/bpf-next/tools/lib/perf/tests/main.c

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/tests/main.c`
Minimal test runner wiring the four test groups and recording global verbosity/failure counters from `internal/tests.h`. Its integration role is simply suite aggregation; behavior depends on the `__T` macros and test helpers not shown here.

# Research: sources/bpf-next/tools/perf/util/print-events.h

Source group: `group-004558-5dc18739747e`
Grouped report: `Docs/researches/groups/group-004558-5dc18739747e_research.md`

## `sources/bpf-next/tools/perf/util/print-events.h`
Header for event-printing callbacks and top-level print helpers. The main contract is `struct print_callbacks`, which abstracts formatting/output policy while the util code supplies discovered events and metrics. Integration role: callers such as `perf list` can provide custom renderers without duplicating discovery logic. Study note: `print_event()`’s parameter order matters because several call sites in `print-events.c` rely on it directly.

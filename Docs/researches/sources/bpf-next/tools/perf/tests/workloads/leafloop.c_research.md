# Research: sources/bpf-next/tools/perf/tests/workloads/leafloop.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/tests/workloads/leafloop.c`
Purpose: minimal parent→leaf call chain with a hot leaf loop, meant for symbol visibility in `perf script`. Important symbols are explicitly non-inlined `leaf` and `parent`, plus signal-driven termination via `done`; risk is low, but semantics depend on the compiler respecting the external `noinline` annotation.

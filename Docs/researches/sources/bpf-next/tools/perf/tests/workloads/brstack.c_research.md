# Research: sources/bpf-next/tools/perf/tests/workloads/brstack.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/tests/workloads/brstack.c`
Purpose: synthetic workload for branch stack sampling, deliberately emitting conditional branches, direct calls, indirect calls, and returns. Important symbols are `brstack_bar`, `brstack_foo`, `brstack_bench`, `BENCH_RUNS`, and `DEFINE_WORKLOAD(brstack)`; risk is that optimizer behavior could reduce the intended branch pattern if surrounding build flags change.

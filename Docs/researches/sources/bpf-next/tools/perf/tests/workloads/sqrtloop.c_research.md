# Research: sources/bpf-next/tools/perf/tests/workloads/sqrtloop.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/tests/workloads/sqrtloop.c`
Purpose: floating-point/math workload that repeatedly calls `sqrt(rand())` in a child process for a bounded time. Important symbols are `__sqrtloop`, `sqrtloop`, `done`, and the `fork`/`wait` structure; dependencies include `libm`, signals, and process control. Study note: because the actual loop runs in the child, tests using this workload must account for process-tree behavior rather than a single-threaded in-process loop.

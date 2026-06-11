# Research: sources/bpf-next/tools/perf/tests/workloads/datasym.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/tests/workloads/datasym.c`
Purpose: workload for data-symbol profiling, repeatedly reading and writing fields of a cacheline-aligned global buffer in `.data`. Important symbols are `struct buf`, `workload_datasym_buf1`, `done`, and `datasym`; dependencies are only basic signal/alarm handling. Study note: the branch on `data1 == 123` is deliberate noise to avoid Arm N1 SPE sampling bias, so the loop shape matters for test reliability.

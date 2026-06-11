# Research: sources/bpf-next/tools/perf/tests/workloads/landlock.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/tests/workloads/landlock.c`
Purpose: syscall-argument workload for `landlock_add_rule`, added because it exercises enum-like arguments in `perf trace` augmentation. Important symbols are the fallback syscall number and local definitions for `LANDLOCK_*` constants and attr structs, plus two `syscall(__NR_landlock_add_rule, ...)` invocations; integration role is trace decoding rather than functional Landlock enforcement. Risk/study notes: it intentionally ignores syscall results and carries compatibility shims for systems lacking modern `<linux/landlock.h>`.

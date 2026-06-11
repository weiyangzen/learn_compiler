# Research: sources/bpf-next/tools/perf/bench/futex-hash.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/futex-hash.c`
- Purpose: stresses kernel futex hash lookup by issuing failing `FUTEX_WAIT` calls over many futex addresses/threads.
- Important symbols/configuration: `bench_futex_parameters params`, `workerfn()`, `futex_wait()` with deliberately wrong expected value, optional `PR_FUTEX_HASH` tuning, and per-thread throughput stats.
- Dependencies/integration/risks: depends on bench-local futex wrappers and CPU affinity; end cleanup uses `free(cpu)` instead of `perf_cpu_map__put(cpu)`, which stands out against neighboring code.

# Research: sources/bpf-next/tools/perf/bench/futex-wake-parallel.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/futex-wake-parallel.c`
- Purpose: benchmarks parallel futex wake latency by letting multiple waker threads wake disjoint shares of a common waiter pool.
- Important symbols/configuration: compile-time fallback when `pthread_barrier_t` is unavailable, `thread_data`, `waking_workerfn()`, barrier-synchronized wake start, and per-run/per-summary stats.
- Dependencies/integration/risks: all waiters share one futex to maximize hash-bucket contention; measurement is per-waker latency, not end-to-end waiter completion latency.

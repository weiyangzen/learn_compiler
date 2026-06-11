# Research: sources/bpf-next/tools/perf/bench/futex-lock-pi.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/futex-lock-pi.c`
- Purpose: benchmarks PI futex lock/unlock throughput with either one shared futex or per-thread futexes.
- Important symbols/configuration: `workerfn()` loop around `futex_lock_pi()`/`futex_unlock_pi()`, `create_threads()`, `params.multi`, and shared stats/synchronization.
- Dependencies/integration/risks: requires PI futex kernel support and uses CPU affinity per thread; the `goto again` retry path means transient lock-acquisition failures are absorbed into the measurement.

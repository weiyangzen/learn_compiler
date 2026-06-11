# Research: sources/bpf-next/tools/testing/selftests/timers/threadtest.c

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/threadtest.c`
Purpose: concurrency stress test for `clock_gettime(CLOCK_MONOTONIC)` consistency, either through a shared globally locked list or per-thread local lists. Important symbols: `checklist()`, `shared_thread()`, `independent_thread()`, `done`, `global_list`, and CLI options `-t`, `-n`, `-i`. Dependencies/integration: pthreads plus kselftest exit helpers. Risks/study notes: the monotonicity check uses `if ((b->tv_sec <= a->tv_sec) && (b->tv_nsec < a->tv_nsec))`, which misses some cross-second regressions and is weaker than a full lexicographic compare.

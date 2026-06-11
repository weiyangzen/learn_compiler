# Research: sources/bpf-next/tools/perf/bench/futex-requeue.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/futex-requeue.c`
- Purpose: measures futex requeue latency by blocking threads on `futex1` and moving them to `futex2`, optionally via PI-aware operations.
- Important symbols/configuration: `workerfn()` (`futex_wait` vs `futex_wait_requeue_pi`), `params.nrequeue`, `params.broadcast`, `params.pi`, timing stats, and wake-after-requeue cleanup for the non-PI path.
- Dependencies/integration/risks: relies on repeated setup/teardown per `bench_repeat`; PI mode semantics differ because one waiter is always awoken, so reported counts are adjusted manually.

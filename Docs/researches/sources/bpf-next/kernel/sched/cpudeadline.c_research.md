# Research: sources/bpf-next/kernel/sched/cpudeadline.c

Source group: `group-003932-7acf04ef7d94`
Grouped report: `Docs/researches/groups/group-003932-7acf04ef7d94_research.md`

## `sources/bpf-next/kernel/sched/cpudeadline.c`
- Purpose: maintains a global max-heap of CPUs keyed by their earliest runnable deadline, allowing deadline scheduling to find CPUs whose current deadline state can accept a migrating task.
- Important symbols: heap primitives `cpudl_heapify_up/down()`, selection path `cpudl_find()`, mutators `cpudl_set()` / `cpudl_clear()`, and lifecycle `cpudl_init()` / `cpudl_cleanup()`.
- Dependencies/integration: used by the SCHED_DEADLINE class through `rq->rd->cpudl`; depends on cpumasks, `dl_time_before()`, CPU capacity helpers, and per-CPU rq state.
- Risks/study notes: `elements[]` serves both as heap slots and a CPU-to-index map via `elements[cpu].idx`, which is compact but easy to misread. Concurrency is protected by `cp->lock`; free-CPU handling is intertwined with heap presence and the `online` flag passed to `cpudl_clear()`.

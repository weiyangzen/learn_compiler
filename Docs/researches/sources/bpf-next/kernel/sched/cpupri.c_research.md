# Research: sources/bpf-next/kernel/sched/cpupri.c

Source group: `group-003932-7acf04ef7d94`
Grouped report: `Docs/researches/groups/group-003932-7acf04ef7d94_research.md`

## `sources/bpf-next/kernel/sched/cpupri.c`
- Purpose: tracks CPU priority classes for RT scheduling so migration decisions can find CPUs running lower-priority RT work with near-constant-time bitmap lookups.
- Important symbols: `convert_prio()`, internal probe `__cpupri_find()`, public search `cpupri_find()` / `cpupri_find_fitness()`, and mutator/lifecycle functions `cpupri_set()`, `cpupri_init()`, `cpupri_cleanup()`.
- Dependencies/integration: used by scheduler root domains and RT/DL balancing; relies on per-priority cpumasks plus atomic counts and memory barriers to publish mask/count changes safely enough for racy readers.
- Risks/study notes: the mapping in `convert_prio()` is inverted relative to Linux prio numbers, so `cpupri` values are conceptual scheduler classes, not raw `p->prio`. Search is intentionally racy and best-effort; comments explain why stale mask/count views are tolerated.

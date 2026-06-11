# Research: sources/bpf-next/kernel/sched/cpudeadline.h

Source group: `group-003932-7acf04ef7d94`
Grouped report: `Docs/researches/groups/group-003932-7acf04ef7d94_research.md`

## `sources/bpf-next/kernel/sched/cpudeadline.h`
- Purpose: public scheduler-internal definition of the CPU-deadline heap data structure and API.
- Important symbols: `IDX_INVALID`, `struct cpudl_item { dl, cpu, idx; }`, `struct cpudl { lock, size, free_cpus, elements; }`, and the exported find/set/clear/init/cleanup prototypes.
- Dependencies/integration: consumed by deadline scheduling and root-domain code; requires `spinlock.h`, `types.h`, and `cpumask_var_t`.
- Risks/study notes: the API assumes callers already obey rq-locking rules documented in the `.c` file; `elements` ownership/lifetime is manual and must be paired with `cpudl_init()` / `cpudl_cleanup()`.

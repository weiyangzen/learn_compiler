# Research: sources/bpf-next/kernel/cgroup/cpuset-v1.c

Source group: `group-003908-b9be8b431a12`
Grouped report: `Docs/researches/groups/group-003908-b9be8b431a12_research.md`

## `sources/bpf-next/kernel/cgroup/cpuset-v1.c`
- Purpose: legacy cpuset-v1-specific behavior, especially deprecated control files, memory-pressure metering, legacy validation rules, hotplug task evacuation, spread-flag propagation, and scheduler-domain generation.
- Important symbols: `struct cpuset_remove_tasks_struct` for async empty-cpuset migration; `fmeter_*()` and global `cpuset_memory_pressure_enabled`; file handlers `cpuset_read_u64()`, `cpuset_write_u64()`, `cpuset_read_s64()`, `cpuset_write_s64()`; validation helpers `cpuset1_validate_change()` and `cpuset1_cpus_excl_conflict()`; scheduler-domain builder `cpuset1_generate_sched_domains()`; exported legacy file table `cpuset1_files[]`.
- Dependencies/integration: uses core cgroup task iteration (`css_task_iter_*`), task migration via `cgroup_transfer_tasks()`, cpuset-wide locking helpers, scheduler domain allocation/attributes, housekeeping CPU masks, and `/proc/<pid>/cpuset` support when enabled.
- Integration role: plugs legacy-only semantics into the broader cpuset subsystem, including old boolean knobs (`cpu_exclusive`, `mem_exclusive`, `memory_pressure_enabled`, spread flags), root-only files, and compatibility behavior such as moving tasks out of hotplug-emptied cpusets.
- Risks: hotplug path intentionally schedules asynchronous migration after mask updates, so transient empty/invalid states exist; deprecated knobs still mutate live behavior and emit one-time warnings; `cpuset1_generate_sched_domains()` relies on union-find over online cpusets and skips subtrees aggressively, so traversal assumptions matter for correctness/perf.
- Study notes: useful entry points are `cpuset1_files[]` to see the user-visible surface, then `cpuset1_validate_change()` for legacy policy, `cpuset1_hotplug_update_tasks()` for migration-on-empty behavior, and `cpuset1_generate_sched_domains()` for the scheduler-facing aggregation logic.

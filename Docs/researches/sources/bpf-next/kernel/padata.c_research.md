# Research: sources/bpf-next/kernel/padata.c

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/padata.c`
- Purpose: generic framework for parallel processing with ordered serialization, plus an init-time multithreaded helper and sysfs-configurable CPU masks.
- Important symbols: `padata_do_parallel()`, `padata_do_serial()`, `padata_do_multithreaded()`, `padata_alloc()/free()`, `padata_alloc_shell()/free_shell()`, `padata_set_cpumask()`.
- Core mechanics: `parallel_data` tracks sequence numbers, per-CPU reorder queues, and serialization queues; parallel callbacks may run out of a bounded global `padata_work` pool, then feed ordered completion through `padata_reorder()`.
- Dependencies: workqueues, RCU, cpumasks, CPU hotplug callbacks, sysfs `kobject` plumbing, and per-CPU allocations.
- Configuration and integration: hotplug support rebuilds internal CPU mappings; sysfs exposes `serial_cpumask` and `parallel_cpumask`; init allocates one `padata_work` per possible CPU.
- Risks and study notes: correctness depends on every parallelized item eventually calling `padata_do_serial()`. Reordering logic handles sequence wraparound and same-CPU completion races. When work items are exhausted, parallel work falls back to the caller context.

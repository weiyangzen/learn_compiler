# Research: sources/bpf-next/lib/cpu_rmap.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/cpu_rmap.c`
- Purpose: reverse map from CPUs to nearest object/IRQ based on affinity and simple topology distance.
- Important symbols: lifecycle `alloc_cpu_rmap()`, `cpu_rmap_get/put()`, `cpu_rmap_add()`, `cpu_rmap_update()`; IRQ glue `irq_cpu_rmap_add/remove()`, `free_irq_cpu_rmap()`.
- Dependencies/config: relies on CPU topology masks (`topology_sibling_cpumask`, `topology_core_cpumask`, `cpumask_of_node`), `kref`, IRQ affinity notifier API.
- Integration role: lets subsystems pick the “best” object for a CPU even when object affinity masks do not fully cover all CPUs; IRQ mode auto-updates as affinities change.
- Risks: distance model is coarse (0 affinity, then sibling/core/node, then stop); updates allocate temporary cpumasks and only consider online CPUs for recalculation; reverse-map entries are `u16` indexed, limiting size.
- Study notes: the main invariant is `near[cpu] = {index, dist}`. IRQ integration stores per-IRQ glue objects in the same object table and releases them via notifier callbacks.

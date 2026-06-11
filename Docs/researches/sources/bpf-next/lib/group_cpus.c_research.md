# Research: sources/bpf-next/lib/group_cpus.c

Source group: `group-003974-3b4f15e3995f`
Grouped report: `Docs/researches/groups/group-003974-3b4f15e3995f_research.md`

## `sources/bpf-next/lib/group_cpus.c`
- Purpose: partition CPUs into groups that are balanced while preserving locality across NUMA nodes, SMT siblings, and optionally clusters.
- Important symbols: `group_cpus_evenly()` is the public API; helpers include `grp_spread_init_one()`, `alloc_groups_to_nodes()`, `alloc_nodes_groups()`, `assign_cpus_to_groups()`, and `__try_group_cluster_cpus()`.
- Dependencies: CPU topology APIs (`topology_sibling_cpumask()`, `topology_cluster_cpumask()`), NUMA node helpers, `cpumask` operations, sorting, and hotplug-visible masks like `cpu_present_mask`.
- Integration role: builds affinity masks for consumers that want even spreading without blindly scattering CPUs across topology boundaries.
- Risks: output is best-effort and may use fewer groups than requested if CPU count is smaller; logic relies on topology masks being sensible; several impossible-state checks use `WARN_ON_ONCE`.
- Study notes: the algorithm is two-stage: spread present CPUs first, then remaining possible-but-not-present CPUs; within a node it prefers siblings early, and if cluster topology is usable it groups at cluster granularity before falling back to node-level spreading; the non-SMP build collapses everything into group 0.

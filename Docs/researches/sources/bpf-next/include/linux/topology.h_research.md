# Research: sources/bpf-next/include/linux/topology.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/topology.h`
- Purpose: generic CPU/NUMA topology accessors, defaults, and iteration helpers layered over arch topology.
- Important symbols: distance constants/macros, NUMA node/cpu accessors (`numa_node_id`, `cpu_to_node`, `numa_mem_id`, `cpu_to_mem`), topology IDs and cpumask defaults, `topology_is_primary_thread()`, NUMA iteration macros `for_each_node_numadist` and `for_each_numa_hop_mask`, per-CPU `cpu_scale`.
- Dependencies: arch topology, cpumask/nodemask, MM zone, SMP, percpu, optional NUMA and memoryless-node configs.
- Integration role: scheduler, NUMA balancing, sysfs topology export, and capacity-aware code query topology via these helpers while architecture code overrides specifics.
- Risks/study notes: this file relies heavily on fallback macros, so behavior on an architecture may be much more trivial than on others; some iterators require RCU and are O(N^2), as documented.

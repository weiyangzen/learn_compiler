# Research: sources/bpf-next/arch/powerpc/mm/numa.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/numa.c`
Implements PowerPC NUMA topology discovery, node/cpu mapping, distance calculation, fake NUMA parsing, and some hotplug/VPHN support. Core state includes `numa_cpu_lookup_table`, `node_to_cpumask_map`, affinity form selection, form1/form2 distance tables, and primary-domain metadata; major flows are `parse_numa_properties()`, `mem_topology_setup()`, `initmem_init()`, and CPU mapping via `numa_setup_cpu()`/`map_cpu_to_node()`.

Dependencies are extensive: device tree properties (`ibm,associativity*`, memory `reg`, dynamic reconfiguration memory), memblock, cpuhotplug, SMT sibling helpers, firmware feature bits, and VPHN hypercalls. Integration role is broad system topology setup, not MMU-specific, but it materially affects memblock node assignment and CPU locality. Risks: many fallback paths silently collapse to `first_online_node`, fake NUMA mutates node IDs during scans, and distance initialization varies sharply across affinity forms.

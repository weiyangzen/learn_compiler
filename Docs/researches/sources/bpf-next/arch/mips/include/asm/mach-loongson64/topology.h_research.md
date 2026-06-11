# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson64/topology.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/topology.h`
Purpose: NUMA topology glue for Loongson64. Under `CONFIG_NUMA` it defines `cpu_to_node`, `cpumask_of_node`, `cpumask_of_pcibus`, and `node_distance`, integrating scheduler/topology and PCI affinity with Loongson’s CPU numbering. Risks/study: `cpumask_of_pcibus()` currently returns `cpu_online_mask`, so bus affinity is coarse despite `pcibus_to_node()` being declared.

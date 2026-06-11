# Research: sources/bpf-next/arch/mips/include/asm/mach-ip27/topology.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ip27/topology.h`
Purpose: NUMA topology API for IP27. It defines `struct cpuinfo_ip27`, `cpu_to_node`, `cpumask_of_node`, `cpumask_of_pcibus`, and `node_distance`, integrating scheduler/topology code with SGI NASID-based placement. Risks/study: PCI-bus affinity depends on external `pcibus_to_node()` implementation.

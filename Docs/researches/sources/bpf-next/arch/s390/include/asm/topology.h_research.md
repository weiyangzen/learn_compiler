# Research: sources/bpf-next/arch/s390/include/asm/topology.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/topology.h`
Scheduler-topology surface for s390: `cpu_topology_s390`, topology accessor macros, update/init hooks, and fallback stubs when `CONFIG_SCHED_TOPOLOGY` is off. NUMA mappings are stubbed to node 0 in this file, so the visible role is mostly CPU hierarchy and polarization/capacity exposure to the scheduler.

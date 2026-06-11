# Research: sources/bpf-next/arch/arm64/include/asm/topology.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/topology.h`
Purpose: arm64 scheduler-topology hooks. It wires arch frequency/capacity/hw-pressure callbacks to `topology_*`, provides NUMA PCI-node helpers, and defines `arch_cpu_is_threaded()` from `MPIDR_MT_BITMASK`. Integration: scheduler accounting/topology update path.

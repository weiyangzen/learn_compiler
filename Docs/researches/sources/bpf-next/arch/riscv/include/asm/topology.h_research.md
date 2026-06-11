# Research: sources/bpf-next/arch/riscv/include/asm/topology.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/topology.h`
RISC-V scheduler topology hook wiring. It remaps generic arch hooks to `arch_topology` frequency/capacity functions and then includes generic topology. Integration role is scheduler invariance/topology reporting, with optional NUMA include.

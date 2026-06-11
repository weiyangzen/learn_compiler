# Research: sources/bpf-next/arch/riscv/include/asm/mmiowb.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/mmiowb.h`
Defines `mmiowb()` as `fence o,w` and pulls in generic pending-write tracking. It is a tiny but important building block for ordered MMIO release under locks.

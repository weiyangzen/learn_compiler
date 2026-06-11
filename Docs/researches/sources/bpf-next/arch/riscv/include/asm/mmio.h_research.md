# Research: sources/bpf-next/arch/riscv/include/asm/mmio.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/mmio.h`
Defines raw, unordered, relaxed, and ordered scalar MMIO accessors with endian conversion and explicit fence strategy for reads/writes. Dependencies are `fence.h` and `mmiowb.h`; study notes are the progression from `__raw_*` to `read*/write*` and the comment that RISC-V lacks implicit ordering between memory and IO spaces.

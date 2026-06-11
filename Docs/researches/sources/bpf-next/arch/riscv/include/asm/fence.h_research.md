# Research: sources/bpf-next/arch/riscv/include/asm/fence.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/fence.h`
Provides fence string/macro helpers and SMP-only acquire/release/full barrier expansions used by atomics and MMIO code. It is tiny but central to ordering semantics across the arch headers.

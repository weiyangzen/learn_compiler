# Research: sources/bpf-next/arch/riscv/include/asm/io.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/io.h`
Builds ordered MMIO block/string accessors (`reads*`, `writes*`, `ins*`, `outs*`) and PCI I/O port emulation on top of `mmio.h`, with explicit fences for ordering against memory and timers. Dependencies include `mmiowb.h`, early ioremap, and MMU PCI IO base definitions; study notes are the careful before/after fence pairs and the distinction between memory-mapped and port-style IO semantics.

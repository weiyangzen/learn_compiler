# Research: sources/bpf-next/arch/riscv/include/asm/fixmap.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/fixmap.h`
Defines the RISC-V fixed virtual address slots, especially FDT mappings, text poke slots, earlycon, and early_ioremap bootmaps, with `__set_fixmap()` interface. Integration is early boot and paging setup; the important study note is the PMD/PGD alignment constraint around the FDT fixmap region.

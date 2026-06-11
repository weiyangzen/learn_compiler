# Research: sources/bpf-next/arch/m68k/include/asm/amigaints.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/amigaints.h`
- Defines Amiga interrupt numbering, especially the mapping from custom chip/CIA sources into Linux IRQ space, plus raw interrupt bit masks for `INTREQR` and CIA ICR bits.
- It integrates platform IRQ setup (`amiga_init_IRQ`) with CIA-specific helpers (`cia_init_IRQ`, `cia_set_irq`, `cia_able_irq`). Study note: some IRQ constants intentionally alias aggregate and sub-source numbers, so callers need to know whether they are targeting the Amiga custom chip level or CIA-internal source.

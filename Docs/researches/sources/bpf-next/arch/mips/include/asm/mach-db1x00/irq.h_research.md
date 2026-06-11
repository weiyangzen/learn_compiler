# Research: sources/bpf-next/arch/mips/include/asm/mach-db1x00/irq.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-db1x00/irq.h`
Purpose: DB1x00 IRQ-count override. It undefines any inherited `NR_IRQS`, keeps `MIPS_CPU_IRQ_BASE` defaultable, and fixes total IRQ count at `152` for MIPS + Au1300 + CPLD lines. Risks/study: the comment documents the arithmetic and is the main integration clue.

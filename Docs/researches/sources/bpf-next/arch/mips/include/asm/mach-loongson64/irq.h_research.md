# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson64/irq.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/irq.h`
Purpose: Loongson64 IRQ-space sizing and base definitions. It builds `NR_IRQS` from legacy, CPU, chained, and 256 IO-PIC lines, and sets `MIPS_CPU_IRQ_BASE`/`GSI_MIN_CPU_IRQ`, integrating Loongson interrupt routing with generic IRQ code. Risks/study: comments distinguish “chained” IRQs from direct device IRQs, which matters for controller design.

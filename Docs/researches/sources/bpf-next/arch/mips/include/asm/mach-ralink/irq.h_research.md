# Research: sources/bpf-next/arch/mips/include/asm/mach-ralink/irq.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/irq.h`
Purpose: Ralink IRQ-space definition. It sets `GIC_NUM_INTRS = 64`, `NR_IRQS = 256`, then includes generic IRQ defaults. Risks/study: actual SoC-specific numbering lives in companion Ralink headers.

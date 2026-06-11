# Research: sources/bpf-next/arch/mips/include/asm/mach-malta/irq.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-malta/irq.h`
Purpose: Malta IRQ-space size override. It sets `NR_IRQS` to `256` then includes generic IRQ defaults. Risks/study: all detailed board IRQ routing lives elsewhere.

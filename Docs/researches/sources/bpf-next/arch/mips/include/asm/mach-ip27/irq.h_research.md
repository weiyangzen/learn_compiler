# Research: sources/bpf-next/arch/mips/include/asm/mach-ip27/irq.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ip27/irq.h`
Purpose: IP27 IRQ-space sizing and named HUB interrupt bases. It sets `NR_IRQS`, includes generic IRQ defaults, and defines HUB pending/timer/base offsets, integrating SGI HUB interrupt routing with Linux IRQ numbering. Risks/study: the split between CPU and HUB IRQ spaces is important for interrupt-controller code.

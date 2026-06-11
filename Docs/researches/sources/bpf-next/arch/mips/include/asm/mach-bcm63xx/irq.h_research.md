# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/irq.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/irq.h`
Purpose: BCM63xx machine-local IRQ-space sizing for generic MIPS code. `NR_IRQS` is fixed at `128` and `MIPS_CPU_IRQ_BASE` at `0`, integrating the platform with the core IRQ subsystem. Risks/study: the ceiling must cover both internal and cascaded external sources declared elsewhere.

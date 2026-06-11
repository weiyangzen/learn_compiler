# Research: sources/bpf-next/arch/mips/include/asm/mach-generic/irq.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-generic/irq.h`
Purpose: generic IRQ-space defaults for MIPS machines. It provides default `NR_IRQS`, `I8259A_IRQ_BASE`, and `MIPS_CPU_IRQ_BASE` policies keyed by config, integrating board headers with the core IRQ subsystem. Risks/study: board headers often override these macros before including this file.

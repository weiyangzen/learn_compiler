# Research: sources/bpf-next/arch/mips/include/asm/mach-lantiq/falcon/irq.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/falcon/irq.h`
Purpose: Falcon machine IRQ-space definition. It sets `NR_IRQS` to `328`, includes `falcon_irq.h`, then generic IRQ defaults. Risks/study: the large count reflects multiple interrupt modules plus extras.

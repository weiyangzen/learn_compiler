# Research: sources/bpf-next/arch/arm/mach-rpc/include/mach/irqs.h

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rpc/include/mach/irqs.h`
Enumerates platform IRQ/FIQ numbers and `NR_IRQS` for RiscPC. Integration role is simple but essential: many files assume these exact numeric assignments when building irqchips and chained handlers.

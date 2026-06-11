# Research: sources/bpf-next/arch/arm/mach-sa1100/include/mach/irqs.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/irqs.h`
Defines SA1100 primary IRQ numbers, per-GPIO IRQs, board-reserved IRQ space, and `NR_IRQS` calculation with optional LoCoMo extension. Integration-wise it is the interrupt namespace shared by machine files and drivers; study the separation between controller IRQs (`IRQ_GPIO0_SC`) and demultiplexed GPIO IRQs (`IRQ_GPIO0`).

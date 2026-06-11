# Research: sources/bpf-next/include/linux/irqchip/arm-vic.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/arm-vic.h`
Purpose: minimal prototype header for the ARM VIC interrupt controller. Key symbol: `vic_init(void __iomem *base, unsigned int irq_start, u32 vic_sources, u32 resume_sources)`. Dependencies: only Linux integer types and MMIO annotation via the prototype. Risks/study notes: purely declarative; all behavior is in implementation.

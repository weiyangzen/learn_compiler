# Research: sources/bpf-next/include/linux/irqchip/irq-sa11x0.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/irq-sa11x0.h`
Purpose: minimal declaration for legacy SA11x0 IRQ initialization without device tree. Key symbol: `sa11x0_init_irq_nodt(int irq_start, resource_size_t io_start)`. Dependencies: `resource_size_t` via included context elsewhere. Risks/study notes: only relevant for old platform bring-up paths.

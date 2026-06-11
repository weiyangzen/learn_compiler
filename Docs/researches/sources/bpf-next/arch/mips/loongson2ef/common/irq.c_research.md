# Research: sources/bpf-next/arch/mips/loongson2ef/common/irq.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/irq.c`
Purpose: common interrupt dispatch/bootstrap. `bonito_irqdispatch()` masks DMA-completion quirks and dispatches the first pending Bonito IRQ, `plat_irq_dispatch()` delegates CPU pending bits to `mach_irq_dispatch()`, and `arch_init_irq()` clears masks/BEV and defers to board IRQ init. Study note: only the first set bit is serviced per entry, so interrupt prioritization is implicit in `__ffs`.

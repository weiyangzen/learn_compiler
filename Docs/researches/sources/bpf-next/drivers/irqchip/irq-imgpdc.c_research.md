# Research: sources/bpf-next/drivers/irqchip/irq-imgpdc.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-imgpdc.c`
- Purpose: Imagination PDC wake controller, exposing peripheral wake lines and syswake lines through one IRQ domain.
- Important symbols: `pdc_intc_priv`, `perip_irq_mask()/unmask()`, `syswake_irq_set_type()`, `pdc_irq_set_wake()`, and the two chained handlers `pdc_intc_perip_isr()` / `pdc_intc_syswake_isr()`.
- Dependencies/integration: platform driver, generic irq chips with multiple chip types, parent IRQ wake propagation, and PDC route/config registers.
- Risks/study notes: domain size is fixed at 16 while `num-perips`/`num-syswakes` are each limited to `SYS0_HWIRQ` independently, so read the hwirq layout carefully. The cached `irq_route` under raw spinlock is central because wake-routing and interrupt-routing bits share one register.

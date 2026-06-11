# Research: sources/bpf-next/drivers/irqchip/exynos-combiner.c

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/irqchip/exynos-combiner.c`
- Purpose: chained irqchip for Samsung Exynos “combiner” blocks that aggregate 8 subinterrupts behind a parent IRQ.
- Important symbols: `struct combiner_chip_data`, `combiner_handle_cascade_irq()`, `combiner_irq_domain_map()`, `combiner_irq_domain_xlate()`, PM save/restore hooks.
- Dependencies/integration: creates a linear IRQ domain from DT, maps parent interrupts with `irq_of_parse_and_map()`, and uses chained handlers plus a simple mask/unmask chip.
- Behavior notes: each combiner group covers 8 sources, grouped into sets of 4 per MMIO block; domain hwirq is `combiner_nr * 8 + bit`.
- Risks/study notes: global `combiner_data`/`combiner_irq_domain` and `max_nr` imply singleton-style initialization; interrupt handling only services the first set bit per parent invocation.

# Research: sources/bpf-next/drivers/irqchip/irq-ingenic.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-ingenic.c`
- Purpose: main Ingenic XBurst interrupt controller driver with 1-chip or 2-chip variants.
- Important symbols: `ingenic_intc_data`, `intc_cascade()`, per-chip generic chip configuration over `JZ_REG_INTC_*`, and `ingenic_intc_of_init()` as the common constructor.
- Dependencies/integration: OF-only, one requested parent IRQ used as a cascade source, linear domain with one generic chip per 32 interrupts, and wake support through generic chip helpers.
- Risks/study notes: uses `request_irq()` rather than a chained handler, so interrupt threading/suspend semantics differ from many simple cascaded irqchips; no explicit teardown exists. Straightforward example of multi-bank generic-chip setup.

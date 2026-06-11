# Research: sources/bpf-next/drivers/irqchip/irq-renesas-irqc.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-renesas-irqc.c`
- Purpose: Renesas IRQC driver for a bank of external interrupts, each backed by its own requested parent IRQ.
- Important symbols: `irqc_irq_set_type()` writes sensing bits into `IRQC_CONFIG(n)` using `irqc_sense`; `irqc_irq_handler()` checks and clears `DETECT_STATUS` before dispatch; `irq_alloc_domain_generic_chips()` is used for the enable/disable path.
- Dependencies/config: platform driver, runtime PM, generic-chip domain, per-IRQ parent interrupts via `platform_get_irq_optional()`.
- Integration role: maps hardware IRQ lines to a linear child domain, programs type/wake behavior locally, and services each line from its requested upstream IRQ.
- Risks: edge modes are marked “Synchronous” only in comments; there is no special handling for asynchronous edge registers shown in the register block; the driver assumes a single generic-chip bank covering `number_of_irqs`.
- Study notes: compared with `irq-renesas-intc-irqpin.c`, this is the simpler “one parent IRQ per line” variant with fewer mode combinations.

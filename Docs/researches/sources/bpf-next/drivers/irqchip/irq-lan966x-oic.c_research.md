# Research: sources/bpf-next/drivers/irqchip/irq-lan966x-oic.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-lan966x-oic.c`
- Purpose: outbound interrupt controller for Microchip LAN966x, with 86 source IRQs spread over three banks.
- Important symbols: `lan966x_oic_chip_regs`, `lan966x_oic_irq_startup()/shutdown()`, banked generic-chip init via `lan966x_oic_chip_init()`, and `lan966x_oic_irq_handler_domain()` using IDENT registers.
- Dependencies/integration: platform driver, `devm_irq_domain_instantiate()`, generic chip domain construction, and one chained parent IRQ.
- Risks/study notes: startup/shutdown do more than mask state: they also map/unmap sources to a destination interrupt by editing MAP registers. The register tables are hardwired for destination 0, so this is currently a single-destination design.

# Research: sources/bpf-next/drivers/irqchip/irq-mscc-ocelot.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-mscc-ocelot.c`
- Purpose: generic-chip based IRQ controller for multiple Microsemi switch families (Ocelot, Serval, Luton, Jaguar2) with per-family register layouts.
- Important symbols: `struct chip_props`, per-family props tables, `ocelot_irq_unmask()`, `ocelot_irq_handler()`, `vcoreiii_irq_init()`.
- Dependencies/integration: OF-only early IRQCHIP declarations, linear domain + generic-chip, one parent cascade IRQ.
- Risks: behavior differences are encoded via flags and offsets only; edge-mode sticky clearing in `ocelot_irq_unmask()` relies on trigger registers being readable/meaningful across replicated banks; family mismatch in DT data would misprogram offsets silently.
- Study notes: compact example of using `domain->host_data` to carry hardware layout metadata rather than per-instance mutable state.

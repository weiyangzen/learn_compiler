# Research: sources/bpf-next/drivers/irqchip/irq-rda-intc.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-rda-intc.c`
- Purpose: Simple root interrupt controller for RDA8810PL with 32 level-triggered lines.
- Important symbols: `rda_handle_irq()` reads `FINALSTATUS` and dispatches highest pending bits; `rda_intc_mask_irq()`/`unmask_irq()` write dedicated set/clear mask registers; `rda_intc_set_type()` accepts only high/low level trigger flags.
- Dependencies/config: early OF init, one linear domain, ARM exception handler installation through `set_handle_irq()`.
- Integration role: requests/maps controller MMIO, masks all sources at boot, creates a 32-line root domain, and dispatches directly from CPU exception entry.
- Risks: no edge-trigger support at all; global `rda_intc_base` and `rda_irq_domain` imply a single instance; failure handling is minimal once the root domain is installed.
- Study notes: this is a compact example of a root irqchip without generic-chip helpers.

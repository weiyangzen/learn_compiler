# Research: sources/bpf-next/drivers/gpio/gpio-em.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-em.c`
Renesas Emma Mobile GIO driver with split MMIO regions, direct GPIO operations, a simple irqdomain, and per-line sense configuration in `GIO_IDT*` registers. `em_gio_priv` owns both base pointers and an `irq_chip`; GPIO free returns pins to input mode, and two parent IRQs share one handler that drains `GIO_MST` and dispatches `generic_handle_domain_irq()`. Risks/study: hardware trigger programming is quite custom, the irqdomain maps every child IRQ with `handle_level_irq`, and correct behavior depends on pinctrl request/free cooperation.

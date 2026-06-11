# Research: sources/bpf-next/drivers/irqchip/irq-davinci-cp-intc.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-davinci-cp-intc.c`
- Purpose: TI DaVinci Common Platform Interrupt Controller driver, acting as a root interrupt controller with programmable polarity/type and channel mapping.
- Important symbols: register offsets for system enable/status, host enable, priority index, per-source polarity/type, and channel map; singleton `davinci_cp_intc_irq_domain`.
- Core flow: root handler reads `DAVINCI_CP_INTC_PRIO_IDX`; if the “NONE” bit is clear it dispatches the 10-bit IRQ number through the domain. Masking temporarily disables host interrupt 1 while clearing a source enable bit.
- Initialization: `davinci_cp_intc_do_init()` requests and maps MMIO, disables all hosts and system interrupts, clears pending state, defaults all channels to priority/channel 7, allocates a legacy domain, and then globally enables interrupt delivery.
- Configuration: `davinci_cp_intc_set_irq_type()` edits per-word polarity and edge/level registers based on Linux trigger type.
- Risks/study notes: handler treats all mapped lines as edge IRQs (`handle_edge_irq` in map) regardless of later type programming; explicit `irq_alloc_descs()`/legacy domain means old-style static IRQ number management.

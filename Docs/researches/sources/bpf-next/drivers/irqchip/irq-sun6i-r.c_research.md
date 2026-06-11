# Research: sources/bpf-next/drivers/irqchip/irq-sun6i-r.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-sun6i-r.c`
Purpose: hierarchical wakeup-capable Allwinner R_INTC driver for NMI, direct IRQs, and muxed IRQs feeding a parent GIC SPI space. Key symbols are `sun6i_r_intc_variant`, global wake bitmaps, custom NMI chip methods (`*_nmi_ack`, `*_nmi_set_type`, delayed ack handling), domain translate/alloc ops, and syscore suspend/resume logic that reprograms wake-only masks. Dependencies are DT hierarchy, GIC SPI bindings, syscore ops, and variant data for mux validity. Integration role: it translates child specs into GIC-compatible fwspecs, gives the NMI a custom chip, and uses suspend/shutdown hooks to switch hardware from normal mode to wake-source mode. Risks/study notes: NMI ack timing is subtle for oneshot/level cases; only certain mux lines are wake-capable based on variant bitmaps; `hwirq` space is shared with parent SPI numbering rather than being a small local index set.

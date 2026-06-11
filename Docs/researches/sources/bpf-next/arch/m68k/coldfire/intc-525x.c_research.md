# Research: sources/bpf-next/arch/m68k/coldfire/intc-525x.c

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/coldfire/intc-525x.c`
Variant of the second GPIO interrupt controller for 525x with independent rising/falling enable bits. Important symbols are `intc2_irq_gpio_mask/unmask/ack`, trigger-type validation in `intc2_irq_gpio_set_type()`, and `MCFINTC2_INTBASE` setup; it depends on `irqd_get_trigger_type()` and dual-bit GPIOINT registers. Integration is board/SoC GPIO edge IRQ support; risks are only edge-trigger types being accepted and behavior depending on callers setting trigger type before unmask.

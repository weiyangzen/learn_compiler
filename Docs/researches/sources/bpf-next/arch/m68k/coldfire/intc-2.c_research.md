# Research: sources/bpf-next/arch/m68k/coldfire/intc-2.c

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/coldfire/intc-2.c`
Interrupt-controller driver for newer ColdFire INTC blocks with 56 programmable plus 7 edge-port sources, optionally doubled across two controllers. Core symbols are `intc_irq_mask/unmask/ack/set_type/startup`, two `irq_chip` variants for normal and edge-port IRQs, and `init_IRQ()`; dependencies are INTC MMIO registers, edge-port registers, and Linux generic IRQ handlers. Integration is primary IRQ domain setup for several SoCs; risks include one-time descending priority assignment via `intc_intpri--`, manual “maskall” bit handling, and split logic for edge-triggered external lines.

# Research: sources/bpf-next/arch/mips/txx9/rbtx4927/irq.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/txx9/rbtx4927/irq.c`
- Purpose/integration: board-specific interrupt nesting for RBTX4927/RBTX4937, especially the IOC sub-controller hanging off TXx9 IRQ space.
- Key symbols/deps: `toshiba_rbtx4927_irq_nested()` reading IOC status, IOC mask/unmask chip ops, `toshiba_rbtx4927_irq_ioc_init()`, `rbtx4927_irq_dispatch()` bridging CP0 pending bits to either CPU IRQs or `txx9_irq()`, and `rbtx4927_irq_setup()`.
- Study notes: IOC interrupts are a third level below the CPU and TXx9 cascade. Ethernet IRQ polarity is forced high-active here.

# Research: sources/bpf-next/arch/powerpc/platforms/52xx/mpc52xx_pic.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/52xx/mpc52xx_pic.c`
Purpose: primary interrupt-controller driver for MPC52xx, modeling critical/main/peripheral groups plus bestcomm task IRQs in a single irqdomain. Important symbols: HW-IRQ encoding macros, separate irqchips for external/main/peripheral/SDMA sources, DT xlate/map ops, `mpc52xx_init_irq()` mapping PIC and SDMA and registering the domain, and `mpc52xx_get_irq()` decoding the encoded status register. Dependencies include OF MMIO lookup, IRQ domain APIs, and SDMA bestcomm register semantics. Integration role: machine files install this as their `init_IRQ`/`get_irq` pair, making every SoC interrupt source visible as a Linux virq. Risks/study notes: the mapping scheme is nontrivial because virqs encode controller group plus source number; bestcomm interrupts are special-cased into a synthetic fourth group.

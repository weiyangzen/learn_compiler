# Research: sources/bpf-next/arch/sh/boards/mach-se/7780/irq.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-se/7780/irq.c`
Purpose: FPGA interrupt and PCI interrupt-routing setup for SE7780. Important symbols: `init_se7780_IRQ()` unmasks FPGA interrupt registers, explicitly masks SM501, programs `FPGA_INTSEL1/2/3`, enables IRQ-mode handlers with `plat_irq_setup_pins(IRQ_MODE_IRQ)`, sets low-level detection in `INTC_ICR1`, and initializes `FPGA_PCI_INTSEL1/2`. Dependencies/integration: machine vector uses this as the board IRQ entry point. Risks/study: this file programs both peripheral and PCI slot interrupt routing; comments document the intended slot-to-INTA/B/C/D topology.

# Research: sources/bpf-next/arch/powerpc/platforms/52xx/media5200.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/52xx/media5200.c`
Purpose: board support for Media5200, mainly adding an FPGA-backed cascaded interrupt controller for external IRQ lines. Important symbols: `struct media5200_irq`, FPGA IRQ enable/status offsets, IRQ chip ops, chained handler `media5200_irq_cascade()`, domain ops, `media5200_init_irq()`, and board arch setup that tweaks ATA-related GPIO port config. Dependencies include MPC52xx primary PIC setup, OF MMIO/IRQ parsing, and generic IRQ-domain APIs. Integration role: installs the primary SoC PIC first, then layers the FPGA IRQ domain on top of one cascaded parent interrupt. Risks/study notes: the file logs PCI interrupt breakage if FPGA discovery fails; the register naming in cascade code requires careful reading because `status` and `enable` are intentionally read from opposite addresses.

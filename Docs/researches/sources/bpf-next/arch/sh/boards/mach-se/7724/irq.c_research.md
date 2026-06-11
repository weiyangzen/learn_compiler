# Research: sources/bpf-next/arch/sh/boards/mach-se/7724/irq.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-se/7724/irq.c`
Purpose: custom FPGA IRQ allocation and chained demux for SE7724. Important symbols: `struct fpga_irq`, helper `fpga2irq()` / `get_fpga_irq()`, simple `irq_chip` mask/unmask methods that edit FPGA mask registers, `se7724_irq_demux()` that walks set bits in status registers, and `init_se7724_IRQ()` which allocates a block of Linux IRQ descriptors and chains CPU `IRQ0/1/2`. Dependencies/integration: unlike the domain-based boards, it allocates fixed descriptors at `SE7724_FPGA_IRQ_BASE`. Risks/study: this is older/manual IRQ-space management; descriptor allocation failure aborts FPGA IRQ exposure entirely.

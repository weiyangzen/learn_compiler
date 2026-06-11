# Research: sources/bpf-next/arch/sh/boards/mach-highlander/irq-r7780mp.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-highlander/irq-r7780mp.c`
Purpose: FPGA interrupt-controller description for the R7780MP board. Important symbols: `vectors[]`, `mask_registers[]`, `irl2irq[]`, and `highlander_plat_irq_setup()`; it probes board identity by reading `0xa4000700`, registers an INTC descriptor, and returns an IRL-to-IRQ translation table. Dependencies/integration: consumed by `mach-highlander/setup.c` for chained IRQ demux setup. Risks/study: hardware detection is a raw magic-value comparison, and the mask layout encodes board wiring implicitly.

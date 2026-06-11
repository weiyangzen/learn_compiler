# Research: sources/bpf-next/arch/sh/boards/mach-sdk7780/irq.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-sdk7780/irq.c`
Purpose: FPGA-backed interrupt controller setup for SDK7780. Important symbols: a single interrupt source enum (`SMC91C111`), `fpga_vectors`, `fpga_mask_registers`, and `init_sdk7780_IRQ()` which masks all FPGA interrupts, configures IRL pins through `FPGA_IMSR`, and registers the controller. Dependencies/integration: machine vector in `setup.c` points here. Risks/study: only Ethernet is represented in the visible interrupt table, so this file is intentionally narrow.

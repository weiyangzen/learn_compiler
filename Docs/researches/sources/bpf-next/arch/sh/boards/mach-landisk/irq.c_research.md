# Research: sources/bpf-next/arch/sh/boards/mach-landisk/irq.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-landisk/irq.c`
Purpose: LANDISK FPGA interrupt-controller description. Important symbols: interrupt source enum, `vectors_landisk[]`, `mask_registers_landisk[]`, and `init_landisk_IRQ()` which registers the controller and clears power-interrupt status. Dependencies/integration: machine vector in `setup.c` uses `init_landisk_IRQ`. Risks/study: interrupt mapping is compact but fully board-wired; clearing `PA_PWRINT_CLR` during init is necessary to avoid stale switch/power IRQs.

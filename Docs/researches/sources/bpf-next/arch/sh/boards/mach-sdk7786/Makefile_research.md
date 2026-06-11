# Research: sources/bpf-next/arch/sh/boards/mach-sdk7786/Makefile

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-sdk7786/Makefile`
Purpose: build routing for SDK7786. Important configuration: always links `fpga.o`, `irq.o`, `nmi.o`, `setup.o`; optionally adds `gpio.o` for `CONFIG_GPIOLIB` and `sram.o` for `CONFIG_HAVE_SRAM_POOL`. Integration role: this board is split into reusable FPGA service layers. Risks/study: optional GPIO/SRAM support means some visible runtime features depend on generic kernel capabilities, not just board config.

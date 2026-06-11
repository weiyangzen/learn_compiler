# Research: sources/bpf-next/arch/sh/boards/mach-se/7724/setup.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-se/7724/setup.c`
Purpose: large MS7724SE board-integration file covering Ethernet (SMC91x and SH-Eth), LCDC, CEU0/1, FSI audio, NOR flash, KEYSC, USB host/gadget, SDHI, IrDA, VOU, I2C codec, self-refresh, and CEU reserved memory. Important symbols/configuration: many `platform_device` definitions, EEPROM-based `sh_eth_init()` MAC loading, switch-controlled display-mode selection via `SW4140`, `devices_setup()` handling reset-release and extensive pinmux/clock setup, and `ms7724se_mv_mem_reserve()` reserving separate CEU buffers. Dependencies/integration: SH7724 clock/pinmux, regulator framework, memblock, DMA coherent memory, and both `arch_initcall` and `device_initcall`. Risks/study: this is a high-coupling board file with DIP-switch-dependent display configuration, raw FPGA reset sequencing, and many peripherals sharing port-mux state.

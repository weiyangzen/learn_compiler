# Research: sources/bpf-next/arch/sh/boards/mach-ecovec24/setup.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-ecovec24/setup.c`
Purpose: full board bring-up for the SH7724 EcoVec platform, including device descriptions, pinmuxing, clocks, regulators, I2C/SPI population, USB mode selection, CEU DMA reservation, and suspend hooks. Important symbols/configuration: large sets of `platform_device`, `resource`, and `*_plat_data` structures for flash, Ethernet, USB host/device/USBHS, LCDC/backlight, CEU, I2C sensors/codecs, KEYSC, touchscreen, SDHI/MMCIF/MMC-over-SPI, FSI audio, IrDA, and VOU; `arch_setup()` performs raw GPIO and MMIO sequencing, while `devices_setup()` loads the MAC from EEPROM and `ecovec_mv_mem_reserve()` reserves coherent CEU memory via `memblock_*`. Dependencies/integration: tightly coupled to SH7724 pin functions, SH clock framework, DMA coherent-memory declarations, regulator/gpiod lookup tables, and initcall ordering (`arch_initcall`, `device_initcall`). Risks/study: this file is the board’s integration hub and is full of mode-switch assumptions (`CONFIG_*`, DIP-switch positions, GPIO polarity, hard-coded clocks, direct register writes); failures in init ordering or missing GPIO/clock requests can silently disable subsystems.

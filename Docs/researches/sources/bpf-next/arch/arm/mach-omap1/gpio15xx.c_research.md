# Research: sources/bpf-next/arch/arm/mach-omap1/gpio15xx.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/gpio15xx.c`
Purpose: platform-device registration for OMAP15xx MPU IO and GPIO bank. Important symbols: resource tables, `omap_gpio_reg_offs` for MPUIO and bank1, `omap_gpio_platform_data`, `omap15xx_gpio_init()` (`postcore_initcall`). Dependencies: generic `omap_gpio` driver and OMAP IRQ numbering. Integration role: exposes the two GPIO controllers early enough that board `init_machine` code can use GPIO APIs. Risks/study notes: register layouts are encoded manually; early init ordering is explicitly required for board files like AMS Delta.

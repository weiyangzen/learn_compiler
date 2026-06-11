# Research: sources/bpf-next/arch/arm/mach-omap1/serial.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/serial.c`
Purpose: registers OMAP1 UARTs as a `serial8250` platform device, initializes clocks/MMIO, and optionally configures serial wakeup via GPIO remuxing. Important symbols: `serial_platform_data[]`, `omap_serial_reset()`, `omap_serial_init()`, `omap_serial_wake_trigger()`, `omap_serial_wakeup_init()`. Dependencies/integration: uses clock framework, pinmux, 8250 platform glue, and optional `CONFIG_OMAP_SERIAL_WAKE` GPIO descriptors. Risks/study notes: UART clock rates differ by SoC and are set manually; mappings are permanent `ioremap()`s. Wakeup support depends on re-routing RX pins to GPIOs during sleep, which is fragile but clearly intentional.

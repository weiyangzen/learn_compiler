# Research: sources/bpf-next/arch/arm/mach-omap1/board-ams-delta.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/board-ams-delta.c`
Purpose: full board-file setup for the Amstrad E3/Delta, including latches, keypad, NAND, LCD, audio, modem, serio keyboard, LEDs, regulators, and FIQ dependencies. Important symbols: large keymap, latch MMIO mappings, many `platform_device`s and `gpiod_lookup_table`s, `omap_gpio_deps_init()`, `ams_delta_latch2_init()`, `ams_delta_init()`, modem PM domain/init, and `MACHINE_START(AMS_DELTA, ...)`. Dependencies: OMAP mux/serial/USB/I2C helpers, basic-mmio-gpio, fixed regulators, GPIO lookups, FIQ init, platform-specific devices like `ams-delta-serio` and `ams-delta-audio`. Integration role: orchestrates strict board bring-up order, especially around latch GPIOs, keyboard power/data lines, modem reset, and FIQ installation. Risks/study notes: highly order-sensitive legacy board code with many implicit contracts; several comments document that safe initial latch values are required before drivers probe.

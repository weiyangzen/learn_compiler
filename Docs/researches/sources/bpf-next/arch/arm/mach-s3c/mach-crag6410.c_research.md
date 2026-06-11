# Research: sources/bpf-next/arch/arm/mach-s3c/mach-crag6410.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/mach-crag6410.c`
- Purpose: non-DT machine description for Wolfson Cragganmore 6410; sets UART, LCD, keypad, GPIO keys, DM9000, MMC, I2C, SPI chip-select mapping, PMIC/regulator topology, LED GPIO expander, backlight, and device registration.
- Dependencies/integration: ties together Samsung core devices (`s3c_device_*`), WM831x PMICs, board-local GPIOs, `samsung_keypad_set_platdata()`, `s3c64xx_spi0_set_platdata()`, and `s3c64xx_pm_init()`. Risks: heavy hard-coded GPIO/resource wiring, many `gpio_request()` calls ignore failures, duplicate supply naming is intentional but brittle, and this path only applies to legacy board-file boot via `MACHINE_START`.

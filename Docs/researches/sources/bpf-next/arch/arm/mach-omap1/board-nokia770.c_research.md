# Research: sources/bpf-next/arch/arm/mach-omap1/board-nokia770.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/board-nokia770.c`
Purpose: Nokia 770 board-file init for keypad, LCD, touchscreen, CBUS devices, USB, MMC, and GPIO-based IRQ plumbing. Important symbols: software nodes for GPIO chips and peripherals, `nokia770_keymap`, SPI board info for `lcd_mipid` and `ads7846`, optional MMC/CBUS init helpers, `nokia770_irq_gpio_table`, and `omap_nokia770_init()`. Dependencies: OMAP keypad/USB/MMC/serial helpers, software-node/property APIs, GPIO lookups, SPI/I2C registration, board-specific extcon string `"tahvo-usb"`. Integration role: converts a non-DT board into platform devices and lookup tables, then registers bus-attached child devices with board properties. Risks/study notes: uses many late-bound GPIO descriptors and software nodes; init correctness depends on precise registration ordering.

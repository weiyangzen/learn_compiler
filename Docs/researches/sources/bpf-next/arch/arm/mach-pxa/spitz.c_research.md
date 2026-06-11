# Research: sources/bpf-next/arch/arm/mach-pxa/spitz.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/spitz.c`
Board file for Sharp Spitz/Akita/Borzoi: configures MFP pins, registers on-board devices (SCOOP, PCMCIA, keypad, gpio-keys, LEDs, SPI touchscreen/LCD/MAX1111, MMC, OHCI, framebuffer, NAND/NOR, I2C, audio), and sets machine descriptors/restart behavior. Dependencies span many legacy platform-data APIs and software-node/property plumbing; main risks are model-specific conditionals (`machine_is_akita()`/`borzoi`), shared power rails between CF/SD, and implicit coupling to `spitz_pm.c`, `spitz.h`, `sharpsl_pm.h`, and bootloader memory layout.

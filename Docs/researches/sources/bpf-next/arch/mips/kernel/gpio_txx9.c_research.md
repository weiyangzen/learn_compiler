# Research: sources/bpf-next/arch/mips/kernel/gpio_txx9.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/gpio_txx9.c`
Purpose: simple GPIO chip driver for TXx9 SoC GPIO registers.

Key symbols/configuration: global `txx9_pioptr`, `txx9_gpio_lock`, callbacks `txx9_gpio_get/set`, `txx9_gpio_dir_in/out`, and static `gpio_chip txx9_gpio_chip`. `txx9_gpio_init()` maps MMIO and registers the chip.

Dependencies/integration: uses raw MMIO access to `struct txx9_pio_reg`, Linux gpiolib, `ioremap()`, `gpiochip_add_data()`, and `mmiowb()` for ordering.

Risks/study notes: register updates are read-modify-write and serialized with a spinlock; any missing locking would lose concurrent bit updates. No cleanup/unmap path is visible here, so this looks like early/platform lifetime setup.

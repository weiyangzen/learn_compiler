# Research: sources/bpf-next/drivers/gpio/gpio-mpfs.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mpfs.c`
- Purpose: Regmap-backed GPIO driver for Microchip PolarFire SoC/CoreGPIO blocks, with per-line direction and optional per-line interrupts.
- Important symbols/configuration: per-line control registers `MPFS_GPIO_CTRL(i)`; different input/output register offsets for MPFS vs CoreGPIO via `struct mpfs_gpio_reg_offsets`; interrupt type encodings in bits `[7:5]`.
- Dependencies/integration: platform/OF driver, enabled clock, MMIO regmap with raw-spinlock support; optional multiple parent IRQs are wired into `gpio_irq_chip` with a chained parent handler.
- Risks/study notes: `mpfs_gpio_set()` performs redundant `mpfs_gpio_get()` calls before and after the write; `mpfs_gpio_irq_set_type()` has no default case, so an unsupported `type` can leave `interrupt_type` uninitialized in visible code.

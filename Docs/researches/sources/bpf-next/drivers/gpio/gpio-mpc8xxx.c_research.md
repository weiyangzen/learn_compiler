# Research: sources/bpf-next/drivers/gpio/gpio-mpc8xxx.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mpc8xxx.c`
- Purpose: GPIO driver for multiple MPC8xxx/QorIQ-compatible blocks, including optional IRQ domain support and several SoC-specific quirks.
- Important symbols/configuration: big-endian mirrored line mapping via `mpc_pin2mask()`; `struct mpc8xxx_gpio_devtype` selects custom `get`, `direction_output`, and IRQ-type handling; optional input-buffer enable via `GPIO_IBE`.
- Dependencies/integration: platform driver with OF and ACPI match; uses `gpio_generic_chip_init()` with big-endian flags; optional linear IRQ domain plus shared parent IRQ cascade.
- Risks/study notes: `mpc8xxx_irq_chip.irq_set_type` is global mutable state overwritten in probe based on matched SoC, which assumes a single controller flavor per system; `remove()` manipulates chained-handler state even though probe uses `devm_request_irq()` for the parent IRQ.

# Research: sources/bpf-next/drivers/gpio/gpio-mlxbf3.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mlxbf3.c`
- Purpose: BlueField-3 GPIO driver for two YU blocks, with explicit set/clear MMIO regions and optional shared IRQ handling.
- Important symbols/configuration: separate set/clear/input/cause mappings; `mlxbf3_gpio_irq_chip`; `mlxbf3_gpio_add_pin_ranges()` links GPIO blocks to pinctrl range `"MLNXBF34:00"`.
- Dependencies/integration: platform driver with ACPI match `MLNXBF33`; `gpio_generic_chip_init()` handles data and direction via dedicated MMIO windows; shared parent IRQ is requested directly if available.
- Risks/study notes: `irq_set_type()` accumulates rise/fall enable bits and does not clear stale configuration when changing trigger type; shutdown explicitly disables and clears all interrupts; block identity is inferred from `ngpio` in `add_pin_ranges()`.

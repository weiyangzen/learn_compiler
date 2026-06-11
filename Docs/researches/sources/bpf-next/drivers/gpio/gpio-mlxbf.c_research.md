# Research: sources/bpf-next/drivers/gpio/gpio-mlxbf.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mlxbf.c`
- Purpose: Basic MMIO GPIO driver for first-generation Mellanox BlueField, using the generic GPIO MMIO helper for 54 lines.
- Important symbols/configuration: register offsets for `PIN_STATE`, `PIN_DIR_I/O`, scratchpad, and pad control words; `struct mlxbf_gpio_state` embeds `gpio_generic_chip`.
- Dependencies/integration: platform driver with ACPI match `MLNXBF02`; `gpio_generic_chip_init()` is given 64-bit register width (`sz = 8`) and separate direction input/output registers.
- Risks/study notes: no IRQ support; PM save/restore persists only scratchpad, four pad-control words, and direction registers; `pad_control[MLXBF_GPIO_NR]` stores more entries than this code uses.

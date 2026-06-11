# Research: sources/bpf-next/drivers/gpio/gpio-mlxbf2.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mlxbf2.c`
- Purpose: BlueField-2 GPIO driver with shared direction-lock resource, optional shared parent IRQ, and generic MMIO GPIO backing.
- Important symbols/configuration: global `yu_arm_gpio_lock` resource and mutex; direction mode registers `YU_GPIO_MODE0/1`; optional per-block `npins`; IRQ registers `CAUSE_*` and immutable `mlxbf2_gpio_irq_chip`.
- Dependencies/integration: platform driver with ACPI match `MLNXBF22`; `gpio_generic_chip_init()` for data set/clear operations; shared parent IRQ requested directly when present.
- Risks/study notes: visible PM bug: `gs->csave_regs` is a pointer but is never allocated before suspend/resume dereference; `direction_output()` ignores its `value` argument and only changes mode bits; `irq_set_type()` only sets requested rise/fall bits and never clears previously enabled ones.

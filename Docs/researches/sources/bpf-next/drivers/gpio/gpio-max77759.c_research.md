# Research: sources/bpf-next/drivers/gpio/gpio-max77759.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-max77759.c`
- Purpose: GPIO driver for the Maxim MAX77759 PMIC/MFD child, exposing 2 lines (`GPIO5`, `GPIO6`) and nested GPIO interrupts.
- Important symbols/configuration: `struct max77759_gpio_chip`; MaxQ command wrappers (`*_gpio_trigger_read/write`, `*_gpio_control_read/write`); bitfield macros for trigger, direction, input/output state; `max77759_gpio_irq_chip`; threaded parent IRQ handler `max77759_gpio_irqhandler()`.
- Dependencies/integration: platform child of the MAX77759 MFD; depends on `regmap` for `UIC_INT1*` registers and `max77759_maxq_command()` for indirect GPIO control; registers a `gpio_chip` plus nested IRQ domain through `gpio_irq_chip`.
- Risks/study notes: IRQ type support is edge-only and only rising/falling; IRQ configuration forcibly switches affected lines to input in `max77759_gpio_bus_sync_unlock_helper()`; `get()` explicitly compensates for hardware where input status is invalid for output-configured lines.

# Research: sources/bpf-next/drivers/gpio/gpio-max77620.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-max77620.c`
- Purpose: GPIO and nested IRQ driver for MAX77620/MAX20024 PMIC GPIO block.
- Important symbols/configuration: one register per GPIO line (`MAX77620_REG_GPIO0 + offset`); software tracks `irq_type[]` and `irq_enabled[]`, then programs per-line interrupt fields in `irq_bus_sync_unlock`; `set_config()` supports push-pull/open-drain and quantized debounce values.
- Dependencies/integration: platform driver under MAX77620 MFD; requests a parent IRQ and handles level-2 PMIC GPIO status register by dispatching nested child IRQs.
- Risks/study notes: only edge IRQ types are accepted; irq init explicitly disables all hardware GPIO interrupts to clean up bootloader leftovers; `get()` returns either input or output value depending on current direction bit in hardware.

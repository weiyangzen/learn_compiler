# Research: sources/bpf-next/drivers/gpio/gpio-max77650.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-max77650.c`
- Purpose: single-line GPIO driver for MAX77650/77651 charger PMIC, with optional IRQ exposure through `to_irq()`.
- Important symbols/configuration: all state lives in `MAX77650_REG_CNFG_GPIO`; direction, input value, drive mode, output value, and debounce are single-bit fields; `to_irq()` simply returns the platform IRQ named `"GPI"`.
- Dependencies/integration: platform driver under MAX77650 MFD, using parent regmap and parent I2C client name for labeling.
- Risks/study notes: there is no gpio_irq_chip integration here, only `to_irq()` exposure of a shared IRQ; debounce config only supports enabling the hardware debounce bit, not selecting among durations; one GPIO only, so offset handling is trivial but fixed.

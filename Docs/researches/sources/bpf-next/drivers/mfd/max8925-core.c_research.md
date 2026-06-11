# Research: sources/bpf-next/drivers/mfd/max8925-core.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/max8925-core.c`
- Core MAX8925 MFD glue: declares `mfd_cell` tables for backlight, touch, power, RTC, onkey, and 23 regulator instances, and builds the PMIC’s nested IRQ model with `max8925_irqs[]`, `max8925_irq_chip`, `max8925_irq_init()`, `max8925_device_init()`, and `max8925_device_exit()`. Dependencies are Linux MFD/IRQ APIs plus exported register helpers from `max8925-i2c.c` and register/IRQ constants from `linux/mfd/max8925.h`.
- Important behavior is split-parent IRQ handling: main PMIC IRQ goes through `max8925_irq()`, touchscreen ADC IRQ goes through `max8925_tsc_irq()`, and child devices receive either register resources or mapped IRQ resources. Risks/study notes: `max8925_device_init()` ignores the return value of `max8925_irq_init()`, `max8925_irq_sync_unlock()` uses function-static mask caches that would be shared across multiple chips, and the ADC reference wait loop has no timeout.

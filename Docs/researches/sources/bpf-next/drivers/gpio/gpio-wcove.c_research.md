# Research: sources/bpf-next/drivers/gpio/gpio-wcove.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-wcove.c`
- Purpose: Intel Whiskey Cove PMIC GPIO/IRQ driver, covering 13 physical GPIOs plus a larger virtual GPIO namespace (`WCOVE_VGPIO_NUM` = 94).
- Important symbols/config: control register encoding via `CTLI_*` and `CTLO_*` macros; IRQ updates are deferred through `bus_lock`/`bus_sync_unlock` using `update`, `intcnt`, and `set_irq_mask`.
- Dependencies: parent `intel_soc_pmic`, regmap, regmap IRQ domain lookup (`regmap_irq_get_virq()`), threaded nested IRQ handling, gpiolib IRQ helpers.
- Integration role: probe uses PMIC-shared regmap/IRQ data, registers a gpiochip with IRQ chip, requests the parent threaded IRQ, then clears PMIC mask bits to enable both GPIO interrupt groups.
- Risks/study notes: exported `ngpio` is 94 while many helpers return benign defaults for offsets outside `WCOVE_GPIO_NUM` (13), so callers must rely on gpiolib not to expose unusable lines incorrectly; IRQ status is polled/cleared manually in `wcove_gpio_irq_handler()`.

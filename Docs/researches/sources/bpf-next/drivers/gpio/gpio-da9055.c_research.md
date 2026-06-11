# Research: sources/bpf-next/drivers/gpio/gpio-da9055.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-da9055.c`
DA9055 PMIC GPIO driver, structurally similar to DA9052 but for only 3 lines and a different register layout (`DA9055_REG_GPIO0_1`, `DA9055_REG_GPIO_MODE0_2`). It uses a `reference_gp` template, sleeping operations via `da9055_reg_read/update`, and maps GPIO IRQs through the PMIC regmap IRQ domain. Risks/study: probe still honors legacy platform `gpio_base`, direction is inferred from packed port config bits, and there is no modern descriptor-only policy enforcement in the visible code.

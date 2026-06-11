# Research: sources/bpf-next/drivers/mfd/stpmic1.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/stpmic1.c`
**Purpose:** STPMIC1 PMIC parent with range-limited regmap, regmap-IRQ controller, system power-off handler, and DT child population. **Key symbols:** readable/writeable/volatile access tables, `stpmic1_irqs`, `stpmic1_regmap_irq_chip`, `stpmic1_power_off()`. **Dependencies/integration:** I2C regmap with cached registers; IRQs are exposed through `devm_regmap_add_irq_chip()`, and DT subdevices are populated from children. **Risks/study notes:** shutdown path retries `MAIN_CR.SOFTWARE_SWITCH_OFF` because the PMIC can transiently time out on I2C during poweroff; suspend disables the main IRQ and resume relies on `regcache_sync()` before reenabling.

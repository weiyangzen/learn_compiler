# Research: sources/bpf-next/drivers/mfd/qcom-pm8008.c

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/qcom-pm8008.c`
- Purpose: Qualcomm PM8008 PMIC MFD driver over I2C with custom regmap-IRQ addressing and multi-address regmap attachment.
- Important symbols/config: per-peripheral base addresses (`PM8008_PERIPH_*`), `pm8008_irqs[]` using the `_IRQ` macro with per-IRQ type support metadata, `pm8008_get_irq_reg()` for mixed main/peripheral register addressing, and `pm8008_set_type_config()` for edge/level polarity programming.
- Dependencies: I2C, regmap, regmap-irq, GPIO descriptor API, IRQ-domain fwnode helpers, and OF/MFD core.
- Integration role: probe claims a second I2C address with a dummy device, attaches a secondary regmap, optionally toggles a reset GPIO, creates a dedicated IRQ-domain fwnode, installs the regmap IRQ chip, stores the IRQ domain as drvdata for the GPIO child, and registers regulator/temp-alarm/GPIO child devices.
- Risks: the driver depends on the second address being present at `addr + 1`; reset timing is effectively guessed (`usleep_range(1000, 2000)`); child IRQ numbering is coupled to the custom internal fwnode, so mismatched consumers will fail in non-obvious ways.
- Study notes: `regmap_attach_dev()` is the distinctive piece here, allowing one logical device to expose two register windows while keeping the primary regmap as the default one used for IRQ handling.

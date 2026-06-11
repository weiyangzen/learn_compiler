# Research: sources/bpf-next/drivers/mfd/mt6397-core.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/mt6397-core.c`
- MediaTek PMIC MFD root for several chips (`mt6323`, `mt6328`, `mt6331`, `mt6357`, `mt6358`, `mt6359`, `mt6397`): consumes a parent regmap supplied by the PMIC wrapper, selects chip-specific child tables and IRQ init functions from `chip_data`, reads the chip ID, and registers RTC/regulator/keys/audio/etc. children with chip-specific resources.
- Integration role is the top-level dispatcher that pairs each compatible string to the right resource layout and IRQ backend (`mt6397_irq_init` or `mt6358_irq_init`). Risks/study notes: failure after IRQ init explicitly removes the IRQ domain but there is no visible chip-specific IRQ teardown path here, so long-term cleanup depends on the IRQ backends/devm behavior.

# Research: sources/bpf-next/drivers/mfd/sun4i-gpadc.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/sun4i-gpadc.c`
**Purpose:** Allwinner GPADC MFD core selecting SoC-specific child names, creating MMIO regmap plus regmap-IRQ chip, and registering ADC/hwmon children. **Key symbols:** architecture selector from OF match data, shared IRQ resources, `sun4i_gpadc_regmap_irq_chip`. **Dependencies/integration:** parent disables all interrupts first, then creates nested IRQs on top of the regmap; different compatibles map to different IIO child names. **Risks/study notes:** only the child device names vary here; hardware differences beyond that are not represented in this file, so variant-specific behavior likely lives in children.

# Research: sources/bpf-next/drivers/mfd/sprd-sc27xx-spi.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/sprd-sc27xx-spi.c`
**Purpose:** SPI parent for Spreadtrum SC2730/SC2731 PMICs, providing regmap, IRQ chip setup, charger-type detection export, and DT child population. **Key symbols:** `struct sprd_pmic_data` per PMIC, exported `sprd_pmic_detect_charger_type()`, custom SPI regmap bus, dynamic `regmap_irq` allocation. **Dependencies/integration:** uses `devm_regmap_add_irq_chip()` to create nested IRQs for child devices, and `devm_of_platform_populate()` for subdevices declared in DT. **Risks/study notes:** custom read path is unusual (`spi_read()` with a preloaded address buffer and only `1` byte count despite 32-bit val expectations), so transport semantics deserve verification; suspend/resume only toggles IRQ wake.

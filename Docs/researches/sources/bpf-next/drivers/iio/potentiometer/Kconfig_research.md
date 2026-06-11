# Research: sources/bpf-next/drivers/iio/potentiometer/Kconfig

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/potentiometer/Kconfig`
- Purpose/integration: Kconfig menu enumerating many IIO digital potentiometer drivers across I2C and SPI.
- Key symbols/config: one symbol per vendor family (`AD5110`, `MCP4531`, `TPL0102`, `X9250`, etc.), with bus dependencies and occasional helper selects such as `REGMAP_I2C` for `TPL0102`.
- Risks/study notes: useful as a map of supported parts; there is no shared library here, so each entry generally corresponds to a self-contained driver.

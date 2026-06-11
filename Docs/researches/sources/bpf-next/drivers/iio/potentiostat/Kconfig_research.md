# Research: sources/bpf-next/drivers/iio/potentiostat/Kconfig

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/potentiostat/Kconfig`
- Purpose/integration: Kconfig menu for digital potentiostats in this subset.
- Key symbols/config: only `LMP91000` is defined, depending on I2C and selecting regmap/IIO buffering helpers.
- Risks/study notes: this file mainly shows that the potentiostat category currently contains a single driver.

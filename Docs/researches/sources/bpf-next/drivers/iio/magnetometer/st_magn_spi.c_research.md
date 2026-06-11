# Research: sources/bpf-next/drivers/iio/magnetometer/st_magn_spi.c

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/st_magn_spi.c`
- Purpose/integration: SPI transport frontend for the same ST core, analogous to the I2C file but using `st_sensors_spi_configure()`.
- Key symbols/config: `st_magn_of_match[]` intentionally preserves legacy `-magn` compatibles for some devices; `st_magn_spi_probe()` normalizes `spi->modalias`, resolves settings through `st_magn_get_settings()`, enables power, and hands off to `st_magn_common_probe()`.
- Risks/study notes: compatible-string policy is part of the file’s contract, especially for single-chip vs multi-chip devices. As with I2C, functional bugs are more likely to be in shared-core data or common ST SPI helpers than here.

# Research: sources/bpf-next/drivers/iio/pressure/st_pressure_spi.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/st_pressure_spi.c`
- Purpose: SPI frontend for the same ST pressure family.
- Key symbols: DT compatibility table, `st_press_spi_probe()`, `st_sensors_spi_configure()`, and dual SPI ID naming to keep compatibility with old `*-press` modaliases.
- Dependencies/integration: same shared core as I2C; uses name lookup against `st_press_get_settings()`.
- Risks/study notes: modalias normalization through `st_sensors_dev_name_probe()` matters because the settings table is keyed by exact device names.

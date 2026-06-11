# Research: sources/bpf-next/drivers/iio/accel/adxl313_spi.c

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl313_spi.c`
- Purpose: SPI transport wrapper for ADXL312/313/314.
- Important symbols/configuration: per-variant SPI `regmap_config` with `read_flag_mask`; `adxl313_spi_setup()` for 3-wire enable and I2C disable; SPI/OF ID tables; `adxl313_spi_probe()`.
- Dependencies/integration: forces `SPI_MODE_3`, looks up chip metadata with `spi_get_device_match_data()`, creates a regmap, then calls `adxl313_core_probe()` with the SPI-specific setup callback.
- Risks/study notes: always forcing mode 3 is a strong bus assumption; the setup path disables I2C on the chip, which is correct for dedicated SPI use but is a one-way policy choice at probe time.

# Research: sources/bpf-next/drivers/iio/humidity/hts221_spi.c

Source group: `group-001946-3f8f6bf4d90a`
Grouped report: `Docs/researches/groups/group-001946-3f8f6bf4d90a_research.md`

## `sources/bpf-next/drivers/iio/humidity/hts221_spi.c`
Purpose: SPI transport wrapper for HTS221. Important symbols: SPI flag masks `HTS221_SPI_READ` / `HTS221_SPI_AUTO_INCREMENT`, `hts221_spi_regmap_config`, and `hts221_spi_probe()`. Dependencies: regmap-SPI and shared HTS221 core/PM code. Integration role: mirrors the I2C wrapper but with SPI-specific command formatting before handing off to `hts221_probe()`. Risks/study notes: read vs write flag masks differ from I2C transport; any burst/register access issues must be reasoned through the regmap configuration rather than this thin wrapper.

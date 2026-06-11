# Research: sources/bpf-next/drivers/iio/pressure/bmp280-spi.c

Source group: `group-001959-8afc646a1403`
Grouped report: `Docs/researches/groups/group-001959-8afc646a1403_research.md`

## `sources/bpf-next/drivers/iio/pressure/bmp280-spi.c`
Purpose: SPI frontend and custom regmap-bus adapter for the BMP/BME family. Important symbols/config: `bmp280_regmap_spi_write()`, normal `bmp280_regmap_spi_read()`, and `bmp380_regmap_spi_read()` which drops the mandatory dummy byte used by BMP3xx-class devices; `spi_read_extra_byte` selects the correct bus. Integration role: it bridges SPI protocol quirks into the same `bmp280_common_probe()` core used by I2C. Risks/study notes: the extra-byte read path is the main protocol distinction to verify, and read-size assumptions are bounded by `BME280_BURST_READ_BYTES`.

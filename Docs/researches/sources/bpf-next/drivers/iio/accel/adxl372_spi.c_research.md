# Research: sources/bpf-next/drivers/iio/accel/adxl372_spi.c

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl372_spi.c`
- SPI frontend for ADXL371/372.
- Important symbols: SPI regmap uses 7-bit register addresses plus one pad bit and `BIT(0)` as the read flag; variant selection comes from `spi_get_device_match_data()`.
- Integration role: very thin wrapper that builds a regmap with `devm_regmap_init_spi()` and enters the common `adxl372_probe()`.
- Study note: unlike ADXL367 SPI, this variant can use stock regmap-SPI wiring, so transport complexity is pushed into regmap instead of local message templates.

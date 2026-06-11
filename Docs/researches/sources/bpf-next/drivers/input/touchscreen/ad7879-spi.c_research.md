# Research: sources/bpf-next/drivers/input/touchscreen/ad7879-spi.c

Source group: `group-002032-261fe5c0923c`
Grouped report: `Docs/researches/groups/group-002032-261fe5c0923c_research.md`

## `sources/bpf-next/drivers/input/touchscreen/ad7879-spi.c`
- Purpose: SPI bus wrapper for AD7879/AD7889, again delegating the touchscreen implementation to the shared core.
- Important symbols/config:
  - `MAX_SPI_FREQ_HZ` limits bus speed to 5 MHz.
  - SPI regmap uses 16-bit register/value widths and custom command flags: `AD7879_CMD_MAGIC`, `AD7879_CMD_READ`.
  - `AD7879_DEVID` is `0x7A`, matching the SPI variants.
- Dependencies/integration:
  - Creates transport with `devm_regmap_init_spi()`, then calls `ad7879_probe(&spi->dev, regmap, spi->irq, BUS_SPI, AD7879_DEVID)`.
  - OF compatible is `"adi,ad7879"`.
- Risks:
  - Probe hard-fails if `spi->max_speed_hz` exceeds the datasheet limit; there is no automatic clamping.
  - Like the I2C wrapper, all policy lives in the core; this file only establishes correct SPI framing.
- Study notes: compare with `ad7877.c` to see the shift from manual SPI message construction to regmap-backed access.

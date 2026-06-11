# Research: sources/bpf-next/drivers/iio/accel/adxl380_spi.c

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl380_spi.c`
- SPI transport wrapper for ADXL380-family parts.
- Important configuration: stock regmap-SPI with 7 register bits, 1 pad bit, read flag `BIT(0)`, and no-increment FIFO reads.
- Integration role: obtains variant data from SPI match tables and forwards to `adxl380_probe()`.
- Study note: like the I2C wrapper, this file is intentionally minimal because the common core owns all functional behavior.

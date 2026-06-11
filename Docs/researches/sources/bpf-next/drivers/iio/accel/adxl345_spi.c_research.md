# Research: sources/bpf-next/drivers/iio/accel/adxl345_spi.c

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl345_spi.c`
- Purpose: SPI wrapper for ADXL345/ADXL375.
- Important symbols/configuration: SPI regmap config with multi-byte read flags, max bus frequency constants, optional `adxl345_spi_setup()` for 3-wire mode, variant match tables, and `adxl345_spi_probe()`.
- Dependencies/integration: rejects SPI clocks above 5 MHz, decides whether FIFO reads need an extra delay, optionally configures 3-wire mode, then calls `adxl345_core_probe()`.
- Risks/study notes: FIFO timing behavior is transport-sensitive here; the `needs_delay` policy is entirely derived from `spi->max_speed_hz`, which is sensible but easy to overlook when debugging buffered capture issues.

# Research: sources/bpf-next/drivers/iio/imu/fxos8700_spi.c

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/fxos8700_spi.c`
- Purpose: SPI frontend for FXOS8700.
- Important symbols: probe uses `devm_regmap_init_spi()` and passes the SPI device ID name plus `use_spi = true` into `fxos8700_core_probe()`.
- Dependencies/integration: matches via SPI ID, ACPI, and OF similarly to the I2C frontend.
- Risks/study notes: no SPI-specific behavior is visible in the core subset, so `use_spi` currently looks more like future-proofing than an active branch point.

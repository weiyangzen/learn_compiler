# Research: sources/bpf-next/drivers/iio/accel/st_accel_spi.c

Source group: `group-001924-83e469ee902f`
Grouped report: `Docs/researches/groups/group-001924-83e469ee902f_research.md`

## `sources/bpf-next/drivers/iio/accel/st_accel_spi.c`
- Purpose: SPI transport wrapper for the shared ST accelerometer core.
- Important symbols: `st_accel_of_match[]` and `st_accel_id_table[]` provide SPI/DT matching; `st_accel_spi_probe()` mirrors the I2C probe path with SPI-specific configuration.
- Configuration/modeling: `spi->modalias` is normalized through `st_sensors_dev_name_probe()`, then matched into `st_accel_get_settings()`.
- Dependencies/integration: uses `st_sensors_spi_configure()`, shared `st_sensor_data`, and `st_accel_common_probe()`.
- Risks: same settings-string coupling as the I2C frontend; the file intentionally supports only the SPI-capable subset of the larger settings table.
- Study notes: compare with `st_accel_i2c.c`; the transport wrappers are intentionally symmetric and minimal.

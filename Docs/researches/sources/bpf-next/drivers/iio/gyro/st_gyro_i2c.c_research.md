# Research: sources/bpf-next/drivers/iio/gyro/st_gyro_i2c.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/st_gyro_i2c.c`
Purpose: I2C wrapper for ST gyroscope variants.
Important symbols/configuration: OF match table maps compatibles to device-name strings, `st_sensors_dev_name_probe()` normalizes the runtime name, and wrapper configures transport/power before calling `st_gyro_common_probe()`.
Dependencies/integration: uses ST common I2C helper layer and imports `IIO_ST_SENSORS`.
Risks/study notes: probe success depends on the normalized `client->name` finding a match in `st_gyro_get_settings()`.

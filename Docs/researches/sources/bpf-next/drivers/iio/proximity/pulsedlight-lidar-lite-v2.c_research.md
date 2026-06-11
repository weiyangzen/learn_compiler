# Research: sources/bpf-next/drivers/iio/proximity/pulsedlight-lidar-lite-v2.c

Source group: `group-001961-fe2450965356`
Grouped report: `Docs/researches/groups/group-001961-fe2450965356_research.md`

## `sources/bpf-next/drivers/iio/proximity/pulsedlight-lidar-lite-v2.c`
- Purpose: I2C IIO driver for PulsedLight/Garmin LIDAR-Lite v2/v3 sensors, supporting direct reads, triggered buffering, and runtime PM power gating.
- Important symbols/config: transfer abstraction is split between `lidar_i2c_xfer()` and `lidar_smbus_xfer()` because the device requires a STOP between address and data phases; `lidar_get_measurement()` starts an acquisition, polls status up to 10 times, treats `LIDAR_REG_STATUS_INVALID` as out-of-range, and then reads the 16-bit result.
- Dependencies/integration: matched by `"pulsedlight,lidar-lite-v2"` and `"grmn,lidar-lite-v3"`; depends on either full I2C transfers or SMBus byte/word fallback, plus runtime PM hooks writing `LIDAR_REG_PWR_CONTROL`; integrates with IIO triggered buffers and direct mode.
- Risks/study notes: registration/cleanup is manual rather than devm-managed; the transfer helpers collapse partial-transfer cases to `-EIO`, hiding lower-level error detail; the driver exports only raw distance and scale, leaving interrupt mode and signal-strength support explicitly unimplemented.

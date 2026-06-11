# Research: sources/bpf-next/drivers/hwmon/aht10.c

Source group: `group-001880-d718994f92b1`
Grouped report: `Docs/researches/groups/group-001880-d718994f92b1_research.md`

## `sources/bpf-next/drivers/hwmon/aht10.c`
- Purpose: minimal I2C `hwmon` driver for AHT10/AHT20/DHT20 humidity/temperature sensors, exposing `temp1_input`, `humidity1_input`, and chip `update_interval`.
- Important symbols: `enum aht10_variant`, `struct aht10_data`, `aht10_init()`, `aht10_read_values()`, and variant-specific setup in `aht10_probe()`. AHT20/DHT20 use 7-byte frames plus CRC8 (`crc8_populate_msb`, `AHT20_CRC8_POLY`); AHT10 uses 6-byte frames without CRC.
- Data path: probe initializes the sensor, does an initial measurement, then registers a `hwmon` device through `devm_hwmon_device_register_with_info()`. Reads are on-demand and cached until `min_poll_interval` expires.
- Conversion details: raw 20-bit humidity and temperature fields are unpacked from the frame; temperature becomes milli-Celsius via `((temp * 625) >> 15) * 10 - 50000`, humidity via `((hum * 625) >> 16) * 10`.
- Dependencies/integration: Linux I2C core, hwmon core, OF/I2C match tables, ktime-based throttling, CRC8 helper.
- Risks/study notes: no explicit locking around cached fields or the global CRC table; `aht10_interval_write()` clamps values instead of rejecting too-small intervals despite the comment; `aht10_polltime_expired()` requires strictly greater-than the interval.

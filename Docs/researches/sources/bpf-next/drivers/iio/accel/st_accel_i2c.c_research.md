# Research: sources/bpf-next/drivers/iio/accel/st_accel_i2c.c

Source group: `group-001924-83e469ee902f`
Grouped report: `Docs/researches/groups/group-001924-83e469ee902f_research.md`

## `sources/bpf-next/drivers/iio/accel/st_accel_i2c.c`
- Purpose: I2C transport wrapper for the shared ST accelerometer core.
- Important symbols: `st_accel_of_match[]`, `st_accel_acpi_match[]`, and `st_accel_id_table[]` map firmware/bus identifiers to the device-name strings consumed by `st_accel_get_settings()`. `st_accel_i2c_probe()` performs the transport-specific setup.
- Configuration/modeling: device names may be normalized by `st_sensors_dev_name_probe()` before settings lookup; probe allocates `struct st_sensor_data`, stores chosen settings, configures the bus, enables power, then calls `st_accel_common_probe()`.
- Dependencies/integration: depends on `st_sensors_i2c_configure()`, `st_sensors_power_enable()`, and the shared core exported symbols.
- Risks: name resolution is a hard dependency; if firmware/bus IDs drift from the settings table, probe fails early with `-ENODEV`.
- Study notes: almost no sensor logic lives here; it is a pure identity-and-bus adapter for the shared core.

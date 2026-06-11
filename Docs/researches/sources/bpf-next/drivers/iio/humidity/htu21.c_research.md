# Research: sources/bpf-next/drivers/iio/humidity/htu21.c

Source group: `group-001946-3f8f6bf4d90a`
Grouped report: `Docs/researches/groups/group-001946-3f8f6bf4d90a_research.md`

## `sources/bpf-next/drivers/iio/humidity/htu21.c`
Purpose: IIO driver for Measurement Specialties HTU21 and the humidity side of MS8607, largely delegating protocol work to common `ms_sensors` helpers. Important symbols: `htu21_read_raw()`, `htu21_write_raw()`, per-device channel arrays, and sysfs wrappers for battery/heater state. Dependencies: `../common/ms_sensors/ms_sensors_i2c.h`, SMBus capability checks, and helper calls such as `ms_sensors_ht_read_temperature()`, `ms_sensors_write_resolution()`, and `ms_sensors_read_serial()`. Integration role: probe allocates a generic `ms_ht_dev`, resets the chip, logs serial number, chooses HTU21 vs MS8607 channel exposure, and registers standard IIO/sysfs interfaces. Risks/study notes: most behavior is opaque without the shared ms_sensors code; sample-frequency values are enumerated as a discrete list mapped to `res_index`; the serial number is informational only.

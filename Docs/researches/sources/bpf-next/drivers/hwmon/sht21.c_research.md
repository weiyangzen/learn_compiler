# Research: sources/bpf-next/drivers/hwmon/sht21.c

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/sht21.c`
- Purpose: I2C hwmon driver for Sensirion SHT20/21/25 humidity and temperature sensors.
- Important symbols: `sht21_temp_ticks_to_millicelsius()` and `sht21_rh_ticks_to_per_cent_mille()` implement fixed-point conversions; `sht21_update_measurements()` enforces the datasheet’s max two measurements per second guideline with a 500 ms cache.
- Dependencies/config: SMBus word data, devm hwmon groups, OF/I2C match tables.
- Integration role: probe allocates state and registers sysfs groups exposing temperature, humidity, and an on-demand electronic identification code (`eic`) read via raw I2C transfers.
- Risks/study notes: `eic_read()` ignores CRC bytes from the serial-number transactions and only checks transfer success; `eic` is cached after the first read; no heater/config/status handling is implemented.

# Research: sources/bpf-next/drivers/hwmon/sht4x.c

Source group: `group-001897-6ee6ed50d37f`
Grouped report: `Docs/researches/groups/group-001897-6ee6ed50d37f_research.md`

## `sources/bpf-next/drivers/hwmon/sht4x.c`
- Purpose: I2C hwmon driver for Sensirion SHT4x, exposing temperature, humidity, update interval, and heater control through hwmon plus custom sysfs attributes.
- Important symbols: `struct sht4x_data` caches sensor state; `sht4x_read_values()` handles measurement timing, CRC8 validation, raw-to-milliunit conversion, and heater-followup reads; heater command bytes encode power/time combinations.
- Dependencies/integration: Uses plain I2C (`I2C_FUNC_I2C` required), Linux CRC8 helpers, hwmon `read/write/is_visible` callbacks, and an attribute group for `heater_enable`, `heater_power`, `heater_time`; probe resets the chip and registers one temp, one humidity, and chip update interval channel.
- Risks/study notes: No locking protects shared state across hwmon reads and sysfs writes; `heater_enable_store()` returns `0` on success instead of `count`; min/max constants are defined but not enforced on computed results; `data_pending`/`heating_complete` logic is the key path to study for post-heater measurements.

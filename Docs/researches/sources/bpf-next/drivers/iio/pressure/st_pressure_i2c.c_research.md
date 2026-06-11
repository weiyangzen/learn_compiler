# Research: sources/bpf-next/drivers/iio/pressure/st_pressure_i2c.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/st_pressure_i2c.c`
- Purpose: I2C frontend for the ST pressure family.
- Key symbols: OF/ACPI/I2C match tables, `st_press_i2c_probe()`, `st_sensors_dev_name_probe()`, `st_sensors_i2c_configure()`, and `st_sensors_power_enable()`.
- Dependencies/integration: resolves a sensor name into a `st_sensor_settings` entry, then hands off to shared `st_press_common_probe()`.
- Risks/study notes: naming is important because settings lookup is name-based; unsupported or mismatched names fail probe early.

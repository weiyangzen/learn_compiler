# Research: sources/bpf-next/drivers/iio/imu/bmi160/bmi160_i2c.c

Source group: `group-001947-c741d907f2a7`
Grouped report: `Docs/researches/groups/group-001947-c741d907f2a7_research.md`

## `sources/bpf-next/drivers/iio/imu/bmi160/bmi160_i2c.c`
Purpose: thin I2C transport wrapper for BMI120/BMI160. Important symbols are `bmi160_i2c_probe()`, ID/ACPI/OF match tables, and `pm_ptr(&bmi160_core_pm_ops)`. Integration role: creates an I2C regmap with the shared config and hands control to `bmi160_core_probe()`. Study note: ACPI includes a documented firmware-bug workaround for devices incorrectly advertising `"10EC5280"`.

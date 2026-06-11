# Research: sources/bpf-next/drivers/iio/accel/bmi088-accel-i2c.c

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/bmi088-accel-i2c.c`
Thin I2C frontend for the BMI088 core. It creates an I2C regmap with shared `bmi088_regmap_conf`, reads transport ID data from `i2c_device_id`, and forwards to `bmi088_accel_core_probe()`/`remove()`. Dependencies are the core header, I2C regmap, OF matching, and PM ops via `pm_ptr(&bmi088_accel_pm_ops)`. Integration role: maps compatible strings and I2C IDs to `enum bmi_device_type` so the core can validate or warn on chip-ID mismatch. Study note: this file assumes `id` is present and dereferences `id->driver_data` directly.

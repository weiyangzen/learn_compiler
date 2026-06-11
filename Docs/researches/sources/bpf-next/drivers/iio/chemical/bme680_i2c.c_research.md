# Research: sources/bpf-next/drivers/iio/chemical/bme680_i2c.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/chemical/bme680_i2c.c`
Thin I2C transport wrapper for the BME680 core. It instantiates a regmap with `bme680_regmap_config`, optionally passes the `i2c_device_id` name, and binds runtime PM ops from the core. Integration role is just bus binding; most study value is confirming the core/transport split.

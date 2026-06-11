# Research: sources/bpf-next/drivers/iio/accel/bma400_i2c.c

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/bma400_i2c.c`
- I2C frontend for BMA400.
- Important behavior: creates a regmap from exported `bma400_regmap_config`, identifies the device name from the I2C ID table, and forwards probe into `bma400_probe()`.
- Integration role: binds the common core to the `"bosch,bma400"` I2C device with minimal transport-specific logic.
- Study note: unlike the SPI path, there is no bus warm-up read workaround here.

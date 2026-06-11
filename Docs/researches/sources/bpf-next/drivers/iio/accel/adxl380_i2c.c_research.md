# Research: sources/bpf-next/drivers/iio/accel/adxl380_i2c.c

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl380_i2c.c`
- I2C transport wrapper for ADXL380-family parts.
- Important configuration: 8-bit regmap with `adxl380_readable_noinc_reg()` for FIFO; match tables cover `adxl318`, `adxl319`, `adxl380`, and `adxl382`.
- Integration role: fetches `chip_data` from match data, initializes I2C regmap, then delegates everything to `adxl380_probe()`.
- Study note: feature differentiation lives entirely in the chip descriptor, not in the bus glue.

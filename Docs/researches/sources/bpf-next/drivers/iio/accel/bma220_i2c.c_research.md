# Research: sources/bpf-next/drivers/iio/accel/bma220_i2c.c

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/bma220_i2c.c`
- I2C-specific BMA220 frontend.
- Important behavior: builds regmap from `bma220_i2c_regmap_config`, delegates to `bma220_common_probe()`, then programs the watchdog via `bma220_set_wdt(regmap, BMA220_WDT_1MS)`.
- Integration role: binds OF/I2C ID `"bosch,bma220"` / `"bma220"` and reuses the common PM ops.
- Study note: the I2C path alone touches the watchdog, which is relevant when comparing runtime behavior against SPI.

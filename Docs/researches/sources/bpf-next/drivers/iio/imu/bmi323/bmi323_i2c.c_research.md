# Research: sources/bpf-next/drivers/iio/imu/bmi323/bmi323_i2c.c

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/bmi323/bmi323_i2c.c`
- Purpose: I2C transport glue for BMI323, building a custom regmap bus around the chip’s “two dummy bytes on read” protocol quirk.
- Important symbols: `struct bmi323_i2c_priv` owns the client and temporary RX buffer sized for worst-case FIFO reads; `bmi323_regmap_i2c_read()` strips dummy bytes; `bmi323_i2c_regmap_config` sets 8-bit registers and 16-bit little-endian values.
- Dependencies/integration: depends on `bmi323.h` constants and the exported `bmi323_core_probe()`/`bmi323_core_pm_ops`. ACPI, OF, and legacy I2C IDs all map to the same core driver.
- Risks/study notes: the read path treats any `i2c_transfer()` result `< 0` as failure but does not verify “exactly 2 messages transferred”, which is worth noticing. The ACPI comment documents an intentional shared HID conflict mitigation via chip-ID validation in core probe.

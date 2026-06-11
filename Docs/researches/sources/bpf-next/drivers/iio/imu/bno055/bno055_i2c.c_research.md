# Research: sources/bpf-next/drivers/iio/imu/bno055/bno055_i2c.c

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/bno055/bno055_i2c.c`
- Purpose: simple I2C frontend for BNO055.
- Important symbols: hard-coded `BNO055_I2C_XFER_BURST_BREAK_THRESHOLD 3` tunes common-core burst grouping for the I2C transport; probe builds a standard I2C regmap from `bno055_regmap_config` and calls `bno055_probe(..., true)` to allow SW reset.
- Dependencies/integration: OF compatible is `bosch,bno055`; no PM hooks are defined here, so common code handles runtime behavior internally rather than via explicit `dev_pm_ops`.
- Risks/study notes: the transport is intentionally thin; almost all behavior differences versus serial come from the threshold constant and the `sw_reset` capability flag.

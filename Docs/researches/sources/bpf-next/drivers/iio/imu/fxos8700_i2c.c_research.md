# Research: sources/bpf-next/drivers/iio/imu/fxos8700_i2c.c

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/fxos8700_i2c.c`
- Purpose: I2C frontend for FXOS8700.
- Important symbols: probe creates an I2C regmap from `fxos8700_regmap_config`, optionally uses the I2C device ID string as the device name, and calls `fxos8700_core_probe(..., false)`.
- Dependencies/integration: matches via I2C ID, ACPI `"FXOS8700"`, and OF compatible `"nxp,fxos8700"`.
- Risks/study notes: error handling is older-style than some other files here, using `dev_err` instead of `dev_err_probe`; functionally it is otherwise thin glue.

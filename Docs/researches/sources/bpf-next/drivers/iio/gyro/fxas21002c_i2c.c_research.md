# Research: sources/bpf-next/drivers/iio/gyro/fxas21002c_i2c.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/fxas21002c_i2c.c`
Purpose: I2C wrapper for FXAS21002C.
Important symbols/configuration: simple 8-bit regmap config, I2C and OF match tables, PM pointer to shared core ops, namespace import `IIO_FXAS21002C`.
Integration role: transport instantiation only; all sensor logic lives in the core.
Risks/study notes: naming comes directly from `i2c->name`, so platform IDs control the IIO device name.

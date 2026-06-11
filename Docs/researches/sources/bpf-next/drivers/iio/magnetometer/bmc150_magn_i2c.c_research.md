# Research: sources/bpf-next/drivers/iio/magnetometer/bmc150_magn_i2c.c

Source group: `group-001957-693a5d6d5ddf`
Grouped report: `Docs/researches/groups/group-001957-693a5d6d5ddf_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/bmc150_magn_i2c.c`
- Purpose: thin I2C frontend for the BMC150 shared core.
- Important symbols/config: creates I2C regmap, passes `client->irq` and optional ID-derived name into `bmc150_magn_probe()`, and forwards remove. Dependencies/integration: depends entirely on `bmc150_magn.[ch]`, OF/I2C matching, shared PM ops. Risks/study notes: almost no device-specific logic here, so transport bugs mostly reduce to regmap init or wrong compatibles/IDs.

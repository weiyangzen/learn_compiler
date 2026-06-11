# Research: sources/bpf-next/drivers/iio/humidity/hts221_i2c.c

Source group: `group-001946-3f8f6bf4d90a`
Grouped report: `Docs/researches/groups/group-001946-3f8f6bf4d90a_research.md`

## `sources/bpf-next/drivers/iio/humidity/hts221_i2c.c`
Purpose: I2C transport wrapper for HTS221. Important symbols: `hts221_i2c_regmap_config` with auto-increment on read/write, `hts221_i2c_probe()`, and ACPI/OF/I2C match tables. Dependencies: regmap-I2C and the shared core entrypoint `hts221_probe()`. Integration role: creates the bus-specific regmap then delegates all sensor behavior to the HTS221 core. Risks/study notes: transport identity name is `"hts221_i2c"` while the IIO device name comes from core (`"hts221"`), so logs/module identity and IIO device identity differ.

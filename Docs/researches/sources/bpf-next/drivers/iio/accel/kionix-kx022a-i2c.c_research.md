# Research: sources/bpf-next/drivers/iio/accel/kionix-kx022a-i2c.c

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/kionix-kx022a-i2c.c`
I2C frontend for the KX022A/KX132/KX134 family core. It requires an IRQ, retrieves chip metadata from I2C/OF match data, initializes a transport-specific regmap from the chip’s `regmap_config`, and then calls `kx022a_probe_internal()`. Dependencies are the shared core/header and regmap I2C. Integration role: all chip differentiation is driven by `struct kx022a_chip_info` supplied as match data. Study note: the frontend does not pass the created `regmap` explicitly; `kx022a_probe_internal()` later fetches it from `dev_get_regmap()`.

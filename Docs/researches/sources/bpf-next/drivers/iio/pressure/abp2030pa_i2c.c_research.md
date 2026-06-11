# Research: sources/bpf-next/drivers/iio/pressure/abp2030pa_i2c.c

Source group: `group-001959-8afc646a1403`
Grouped report: `Docs/researches/groups/group-001959-8afc646a1403_research.md`

## `sources/bpf-next/drivers/iio/pressure/abp2030pa_i2c.c`
Purpose: I2C transport wrapper for the ABP2 core. Important symbols/config: `abp2_i2c_read()`, `abp2_i2c_write()`, `abp2_i2c_ops`, and `abp2_i2c_probe()` which requires `I2C_FUNC_I2C` and forwards `client->irq` to the core. Integration role: binds `compatible = "honeywell,abp2030pa"` / `i2c_device_id "abp2030pa"` and imports the `IIO_HONEYWELL_ABP2030PA` symbol namespace. Risks/study notes: it is intentionally thin, so nearly all behavior lives in the core; any I2C-specific bug hunt should start with short read/write handling and IRQ wiring.

# Research: sources/bpf-next/drivers/iio/common/st_sensors/st_sensors_i2c.c

Source group: `group-001941-2d735b915b71`
Grouped report: `Docs/researches/groups/group-001941-2d735b915b71_research.md`

## `sources/bpf-next/drivers/iio/common/st_sensors/st_sensors_i2c.c`
Purpose: I2C transport helper that attaches an ST sensor IIO device to regmap and basic device metadata. Important symbols: two `regmap_config` variants differ only by whether the sensor needs a multiread flag (`0x80`), and `st_sensors_i2c_configure()` chooses between them from `sensor_settings->multi_read_bit`. Dependencies: I2C regmap, `struct st_sensor_data`, and external sensor settings populated before configure is called. Integration role: downstream ST I2C drivers can delegate transport setup and IRQ/name assignment to this helper. Risks: if `multi_read_bit` capability is wrong, burst reads will fail or read the wrong registers. Study notes: the helper also copies `client->irq` into `sdata`, which later enables the trigger path.

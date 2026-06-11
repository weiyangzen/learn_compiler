# Research: sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_i2c.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_i2c.c`
Thin transport binding for ICM-42600 over I2C: validates adapter capability, builds an I2C regmap, applies I2C-specific bus register programming, and hands off to `inv_icm42600_core_probe()`. Important pieces are `inv_icm42600_i2c_bus_setup()`, the `i2c_device_id`/OF match tables, and module registration; it integrates by disabling conflicting interface modes and selecting chip enums from match data, with the notable quirk that the first `INTF_CONFIG6` write intentionally ignores its return value due to documented ACK/filter behavior.

# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/i2c.h

Source group: `group-002578-192f167af754`
Grouped report: `Docs/researches/groups/group-002578-192f167af754_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/i2c.h`
- Purpose: tiny build-time wrapper around I2C driver registration helpers.
- Important symbols: `mlxsw_i2c_driver_register()` / `mlxsw_i2c_driver_unregister()`, either declared normally or stubbed depending on `CONFIG_MLXSW_I2C`.
- Dependencies: Linux I2C headers and Kconfig symbol `CONFIG_MLXSW_I2C`.
- Integration role: lets higher-level drivers such as `minimal.c` conditionally bind to the common mlxsw I2C transport without littering call sites with preprocessor guards.
- Risks: disabled-build stub returns `-ENODEV`, so callers need to handle that as a configuration outcome rather than transport failure.
- Study notes: unlike the PCI stub, the disabled I2C registration path is a hard negative result.

# Research: sources/bpf-next/drivers/i2c/busses/i2c-mlxcpld.c

Source group: `group-001911-3918463718f3`
Grouped report: `Docs/researches/groups/group-001911-3918463718f3_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-mlxcpld.c`
- Purpose: Mellanox LPC/CPLD-backed I2C master driver using direct x86 LPC port I/O rather than MMIO or IRQs.
- Core state: `mlxcpld_i2c_priv` tracks current transfer metadata, polling interval, SMBus-block capability, and a mutex around hardware access; `mlxcpld_i2c_curr_xfer` caches command/address/data layout for the active request.
- Transfer model: `mlxcpld_i2c_xfer()` validates messages, waits for bridge-idle by polling `MLXCPLD_LPCI2C_STATUS_REG`, optionally resets the block, writes metadata/data into LPC registers, and polls for completion in `mlxcpld_i2c_wait_for_tc()`.
- Configuration: capability register bits select one of three `i2c_adapter_quirks` tables (`default`, `ext`, `ext2`) to describe payload limits; optional platform data can adjust clock via `mlxcpld_i2c_set_frequency()` and notify completion.
- Dependencies/integration: platform driver only, with optional `mlxreg` platform data/regmap; exports a numbered `i2c_adapter` for HWMON-class usage.
- Risks: no interrupt path, so all completion/error handling is polling-based. The global template `mlxcpld_i2c_adapter` is mutated in probe (`timeout`, `quirks`, `nr`) before copying into each instance, so multiple instances would share mutable template state. `completion_notify()` reports `mlxcpld_i2c_adapter.nr` rather than `priv->adap.nr`.
- Study notes: this is a hardware-bridge driver with strict combined-write-then-read limits and visible emphasis on SMBus block-read handling via `I2C_M_RECV_LEN`.

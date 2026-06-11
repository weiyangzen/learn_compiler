# Research: sources/bpf-next/drivers/i2c/i2c-core-smbus.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/i2c-core-smbus.c`
- Purpose: always-built SMBus protocol support and I2C-based emulation fallback for adapters without native SMBus transactions.
- Important symbols: CRC/PEC helpers `i2c_smbus_pec()` and friends; public convenience calls like `i2c_smbus_read_byte_data()`; core transfer functions `i2c_smbus_xfer()` and `__i2c_smbus_xfer()`; emulation engine `i2c_smbus_xfer_emulated()`.
- Configuration/data flow: emulation builds `struct i2c_msg` arrays for each SMBus protocol, optionally appends/checks PEC, allocates DMA-safe buffers for block transfers, and falls back only if adapter native `smbus_xfer` returns `-EOPNOTSUPP`.
- Dependencies: core I2C transfer path, adapter algo hooks, tracepoints in `trace/events/smbus.h`, and helpers from `i2c-core.h`.
- Integration role: this is the user-facing SMBus library most client drivers call; higher-level SMBus alert/SPD helpers in `i2c-smbus.c` sit on top of it.
- Risks: emulation has many protocol-specific length rules and buffer ownership cases; invalid block lengths are rejected early, but `I2C_M_RECV_LEN` semantics and PEC adjustment are subtle.
- Study notes: read `__i2c_smbus_xfer()` first, then `i2c_smbus_xfer_emulated()` protocol by protocol; it mirrors the SMBus API surface and shows exactly when the core uses native versus emulated operations.

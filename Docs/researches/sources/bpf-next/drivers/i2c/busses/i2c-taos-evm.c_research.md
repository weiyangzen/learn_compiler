# Research: sources/bpf-next/drivers/i2c/busses/i2c-taos-evm.c

Source group: `group-001915-14c1e1653c46`
Grouped report: `Docs/researches/groups/group-001915-14c1e1653c46_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-taos-evm.c`
- Purpose: Bridge driver that exposes the I2C controller embedded in TAOS serial evaluation modules as a Linux I2C adapter over the `serio` subsystem.
- Important symbols/config: `struct taos_data` stores adapter, optional instantiated client, receive state, cached address, and ASCII command/response buffer; `taos_smbus_xfer()` formats byte or byte-data SMBus transactions into the TAOS serial command language (`@`, `$`, `#`, `<`, `>`), waits for a bracketed response, and parses `ACK/NAK/xNN`; `taos_connect()` resets the EVM, extracts adapter name from the boot banner, disables echo, registers the adapter, and may auto-instantiate a `tsl2550` client based on the name.
- Dependencies/integration: Relies on `serio`, wait queues, SMBus-only I2C algorithm, and optional board-info based child creation.
- Risks/study notes: The protocol is string-based and stateful, so buffer length, exact response length (`pos == 5`), and global wait queue behavior matter. Only SMBus byte and byte-data are supported; unsupported ops return `-EOPNOTSUPP`.

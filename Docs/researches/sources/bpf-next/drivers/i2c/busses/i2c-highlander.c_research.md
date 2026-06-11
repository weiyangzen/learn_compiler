# Research: sources/bpf-next/drivers/i2c/busses/i2c-highlander.c

Source group: `group-001909-fc7cf3d159e6`
Grouped report: `Docs/researches/groups/group-001909-fc7cf3d159e6_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-highlander.c`
- Purpose: SMBus-oriented driver for Highlander FPGA I2C hardware on Renesas boards; supports only `I2C_SMBUS_BYTE_DATA` and `I2C_SMBUS_I2C_BLOCK`.
- Key symbols: `struct highlander_i2c_dev` tracks MMIO base, adapter, completion/IRQ mode, last read timestamp, current buffer and length; module params `iic_force_poll`, `iic_force_normal`, `iic_timeout`, `iic_read_delay` materially change behavior.
- Flow/dependencies: `highlander_i2c_smbus_xfer()` configures mode by payload length, writes command/address/data registers, then dispatches to `highlander_i2c_read()` or `_write()`; completion can be IRQ-driven or busy-polled; custom `smbus_write_data/read_data` convert between byte arrays and 16-bit register windows.
- Risks/study notes: hardware-specific read-delay workaround is central and documented as necessary to avoid garbage reads; only 1/8/16/32-byte payload lengths are accepted; timeout handling in `highlander_i2c_wait_xfer_done()` does not inspect the completion return directly, so read the control flow carefully.

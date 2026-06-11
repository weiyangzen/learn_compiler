# Research: sources/bpf-next/drivers/i2c/busses/i2c-tiny-usb.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-tiny-usb.c`
- Purpose: USB-to-I2C bridge driver for the `i2c-tiny-usb` adapter, exposing it as a Linux `i2c_adapter` via vendor-specific USB control messages.
- Important symbols/config: firmware command IDs (`CMD_*`), status codes (`STATUS_*`), module param `delay` controlling bit-bang timing, `usb_algorithm`, and `usb_quirks` with `I2C_AQ_NO_ZERO_LEN_READ`.
- Dependencies: Linux USB core (`usb_control_msg`, USB ID table) and I2C core (`i2c_add_adapter`, `i2c_algorithm`); driver state is `struct i2c_tiny_usb`.
- Integration role: `probe()` validates interface class, configures adapter metadata, sends `CMD_SET_DELAY`, and registers an adapter tied to the USB device; `disconnect()` tears it down.
- Risks: `usb_read()` copies `len` bytes from the temporary DMA buffer to caller output regardless of short transfer length; `probe()` ignores the return value of `i2c_add_adapter()`; status handling only treats `STATUS_ADDRESS_NAK` specially.
- Study notes: transfer flow is per-message `usb_read`/`usb_write` followed by `CMD_GET_STATUS`; repeated START/STOP is encoded by setting `CMD_I2C_IO_BEGIN/END` on the first/last message.

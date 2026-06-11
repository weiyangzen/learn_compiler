# Research: sources/bpf-next/drivers/i2c/busses/i2c-usbio.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-usbio.c`
- Purpose: Intel USBIO I2C auxiliary-bus driver that tunnels I2C transactions through a USBIO transport layer.
- Important symbols/config: `struct usbio_i2c`, ACPI HID table, supported speed table `usbio_i2c_speeds[]`, chunking helpers for large reads/writes, and adapter quirks disallowing zero-length and repeated-start operations.
- Dependencies: auxiliary bus, ACPI speed discovery (`i2c_acpi_find_bus_speed()`), external USBIO API (`usbio_bulk_msg`, `usbio_acquire/release`, `usbio_get_quirks`, `usbio_get_txrxbuf_len`), and USBIO packet structs from `linux/usb/usbio.h`.
- Integration role: `probe()` binds ACPI IDs, queries transport capabilities and quirks, allocates a shared request buffer, clamps speed to bus capability, and registers an I2C adapter named from `USBIO_I2C_CLIENT` and bus id.
- Risks: multi-message transfers always wrap with `INIT`/`UNINIT` and advertise `I2C_AQ_NO_REP_START`, so combined transactions are intentionally constrained; chunked write behavior varies based on `USBIO_QUIRK_I2C_USE_CHUNK_LEN`.
- Study notes: `usbio_i2c_xfer()` serializes at the USBIO layer, initializes the bus once for the first message address, executes each message individually, then uninitializes regardless of read/write direction.

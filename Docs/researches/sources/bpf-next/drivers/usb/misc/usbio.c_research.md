# Research: sources/bpf-next/drivers/usb/misc/usbio.c

Source group: `group-003444-eb5d045544b5`
Grouped report: `Docs/researches/groups/group-003444-eb5d045544b5_research.md`

## `sources/bpf-next/drivers/usb/misc/usbio.c`
- Purpose: Intel USBIO bridge driver implementing a control/bulk packet protocol over USB and surfacing GPIO/I2C child functions as auxiliary devices.
- Important symbols: `struct usbio_device` owns USB interface state, separate mutex-protected control and bulk paths, TX/RX buffers, a continuously running RX URB, completion `done`, enumerated GPIO/I2C descriptors, and a client list. `struct usbio_client` wraps each auxiliary child and guards bridge detachment.
- Protocol model: control messages use `struct usbio_ctrl_packet`, bulk messages use `struct usbio_bulk_packet`, both with `USBIO_PKTFLAG_*` flags. `usbio_ctrl_msg()` handles EP0 vendor transfers; `usbio_bulk_msg()` handles request/response bulk operations with one outstanding response waited on via `done`.
- Exported API: `usbio_control_msg()`, `usbio_bulk_msg()`, `usbio_acquire()`, `usbio_release()`, `usbio_get_txrxbuf_len()`, `usbio_get_quirks()`, and `usbio_acpi_bind()` are exported in namespace `"USBIO"` for child drivers.
- Probe/init flow: discover endpoints, size buffers from endpoint maxpacket with optional quirks, start RX URB, send handshake/control commands (`HS`, protocol version, firmware version, GPIO enumeration, I2C enumeration), then create auxiliary devices with `usbio_add_client()`.
- Dependencies/integration: relies on `linux/usb/usbio.h` for protocol structs, quirks, and descriptor arrays; uses auxiliary bus, runtime PM, ACPI companion binding, and device-id-specific quirk flags like `USBIO_QUIRK_BULK_MAXP_63`.
- Risks: one shared bulk response path means higher-level callers must serialize correctly with `usbio_acquire()`/`usbio_release()`; `usbio_bulk_recv()` resubmits the URB unconditionally without checking submit errors beyond logging; disconnect completion wakes any waiter with `rxdat_len = 0`, so callers must tolerate protocol-level short/invalid reads.
- Study notes: split the file into three concerns: protocol transport, client lifetime/locking, and enumeration. The lock ordering (`client->mutex` then `usbio->bulk_mutex`) is explicitly part of the API contract.

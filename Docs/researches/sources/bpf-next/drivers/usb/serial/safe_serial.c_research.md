# Research: sources/bpf-next/drivers/usb/serial/safe_serial.c

Source group: `group-003457-fc869dd70d99`
Grouped report: `Docs/researches/groups/group-003457-fc869dd70d99_research.md`

## `sources/bpf-next/drivers/usb/serial/safe_serial.c`
- Purpose: wrapper driver for “safe encapsulated serial” devices that add a 2-byte trailer with payload length and 10-bit CRC, optionally padding packets to max packet size.
- Important symbols: module params `safe` and `padded`; `crc10_table`, `CRC10_FCS`, `fcs_compute10()` implement the trailer CRC; `safe_process_read_urb()` validates/de-encapsulates reads; `safe_prepare_write_buffer()` adds trailer and optional padding.
- Configuration/protocol: `safe_startup()` verifies CDC/class/subclass descriptors and checks interface protocol for CRC-only vs CRC+padded mode.
- Dependencies/integration: relies heavily on usb-serial generic paths; only overrides `process_read_urb`, `prepare_write_buffer`, and `attach`.
- Risks: `length` is stored in `unsigned char` from `urb->actual_length`, so large URBs would truncate. `safe_process_read_urb()` logs every valid packet with `dev_info()`, which is unusually noisy. Padding uses `'0'` bytes, so protocol expectations matter.
- Study notes: this file is mostly a transport shim, not a modem/TTY policy driver; understand it as a framing layer around the generic usb-serial core.

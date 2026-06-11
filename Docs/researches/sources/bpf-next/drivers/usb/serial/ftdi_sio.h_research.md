# Research: sources/bpf-next/drivers/usb/serial/ftdi_sio.h

Source group: `group-003451-ae1dc89e3aeb`
Grouped report: `Docs/researches/groups/group-003451-ae1dc89e3aeb_research.md`

## `sources/bpf-next/drivers/usb/serial/ftdi_sio.h`
- Purpose: Protocol/header file for FTDI usb-serial support. It defines request IDs, bit encodings, status masks, channel numbering, and extensive inline documentation for the USB protocol.
- Important symbols/configuration: Core request constants such as `FTDI_SIO_SET_BAUDRATE_REQUEST`, `FTDI_SIO_SET_DATA_REQUEST`, `FTDI_SIO_SET_MODEM_CTRL_REQUEST`, latency/event-char requests, EEPROM and pin-read requests, baud enums for legacy SIO chips, and modem/line-status bit masks like `FTDI_RS0_CTS`, `FTDI_RS_BI`, and `FTDI_RS_TEMT`.
- Dependencies: Consumed directly by `ftdi_sio.c`; also depends conceptually on FTDI EEPROM layouts and device protocol conventions documented in comments.
- Integration role: Centralizes protocol ABI so the `.c` file can issue vendor control requests and decode returned status bytes consistently across chip families.
- Risks: The comments describe several historical and non-intuitive encodings, especially baud divisors and modem-control semantics. Misreading the 17-bit divisor packing or the special-case values (`0`, `1`, `0x4001`) would produce subtle serial-speed bugs.
- Study notes: This header is more than constants; it is the protocol reference for the driver. The “data format” comments at the end explain why read URBs always begin with modem/line status bytes and why legacy SIO write packets need a prefixed length/status byte.

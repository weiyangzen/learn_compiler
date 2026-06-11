# Research: sources/bpf-next/drivers/i2c/busses/i2c-ljca.c

Source group: `group-001910-22f521b83b77`
Grouped report: `Docs/researches/groups/group-001910-22f521b83b77_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-ljca.c`
- Purpose: USB-backed Intel La Jolla Cove Adapter I2C driver that marshals I2C operations into LJCA firmware commands.
- Important symbols/config: `struct ljca_i2c_rw_packet` is the on-wire command format; `ljca_i2c_dev` holds reusable 60-byte request/response buffers; helpers implement raw `INIT/START/READ/WRITE/STOP`.
- Dependencies/integration: auxiliary driver on `usb_ljca.ljca-i2c`, built on `ljca_transfer()`, uses platform-provided `ljca_i2c_info`, sets adapter quirks to disallow zero-length transfers and cap read/write length to firmware packet size.
- Risks/study notes: each Linux `i2c_msg` is executed as an independent START...STOP sequence, so multi-message repeated-start semantics are not preserved across messages; transfer lengths are limited by the fixed USB packet buffer; error validation is mostly response length/id matching.

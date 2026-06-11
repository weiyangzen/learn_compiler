# Research: sources/bpf-next/drivers/i2c/busses/i2c-diolan-u2c.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-diolan-u2c.c`
- Purpose: USB transport driver for the Diolan U2C-12 USB-to-I2C adapter, implemented as command batching over bulk endpoints.
- Important symbols/configuration: USB command IDs mirror device firmware; global module parameter `frequency` selects requested bus rate; `diolan_usb_transfer()` sends the queued output buffer and then drains one response per queued command.
- Dependencies: USB bulk messaging, Linux I2C core, and the adapter’s firmware command protocol.
- Integration role: converts each Linux I2C transfer into explicit START/address/data/ACK/STOP USB commands and registers a software I2C adapter.
- Risks: response/error decoding is tightly coupled to command ordering, including the heuristic that a NACK on queued command index 1 means address-phase `-ENXIO`; `frequency` is global, not per-device; block reads mutate `msg->len` after receiving the SMBus count byte; buffering is single-threaded through one adapter instance.

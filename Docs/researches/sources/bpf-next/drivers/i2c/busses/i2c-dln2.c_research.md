# Research: sources/bpf-next/drivers/i2c/busses/i2c-dln2.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-dln2.c`
- Purpose: I2C adapter driver for the DLN-2 USB/MFD device, using DLN2 transport commands through the parent MFD core.
- Important symbols/configuration: fixed command set (`DLN2_I2C_READ`, `DLN2_I2C_WRITE`, `DLN2_I2C_ENABLE`); transfer size is capped at `DLN2_I2C_MAX_XFER_SIZE` and exported via adapter quirks; one shared scratch buffer is used because only one bus transfer is expected at a time.
- Dependencies: `linux/mfd/dln2.h`, platform data providing `port`, ACPI companion propagation, and generic I2C core.
- Integration role: a child platform driver under the DLN2 MFD that exposes one Linux I2C adapter per DLN2 port.
- Risks: `dln2_i2c_xfer()` executes messages one by one as independent read/write commands, so there is no visible repeated-start/combined-transaction preservation across message boundaries; functionality bits advertise generic I2C/SMBus support, but protocol semantics are limited by the firmware command set.

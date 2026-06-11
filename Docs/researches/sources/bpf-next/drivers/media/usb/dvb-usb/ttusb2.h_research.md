# Research: sources/bpf-next/drivers/media/usb/dvb-usb/ttusb2.h

Source group: `group-002252-d77760225504`
Grouped report: `Docs/researches/groups/group-002252-d77760225504_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/ttusb2.h`
- Purpose: protocol constant header for TTUSB-style devices.
- Important symbols: command IDs such as `CMD_DSP_DOWNLOAD`, `CMD_POWER`, `CMD_LNB`, `CMD_I2C_XFER`, and others; the comment documents the fixed 64-byte in/out framing with transaction IDs.
- Integration role: shared command vocabulary for `ttusb2.c`.
- Study note: the protocol description is concise and useful; it explains why `ttusb2_msg()` validates sync byte, transaction id, command byte, and return length.

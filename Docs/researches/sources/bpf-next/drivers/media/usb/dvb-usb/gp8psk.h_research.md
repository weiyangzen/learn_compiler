# Research: sources/bpf-next/drivers/media/usb/dvb-usb/gp8psk.h

Source group: `group-002252-d77760225504`
Grouped report: `Docs/researches/groups/group-002252-d77760225504_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/gp8psk.h`
- Purpose: command/debug header for the Genpix driver.
- Important symbols: debug macros `deb_info`, `deb_xfer`, `deb_rc`; vendor-request constants such as `GET_USB_SPEED`, `RESET_FX2`, and version/string reads.
- Dependencies: includes `dvb-usb.h`; relies on `dvb_usb_gp8psk_debug` from the C file.
- Integration role: shared protocol constants between transport and frontend-facing code.
- Study note: only a small subset of commands is defined here; operational commands like `GET_FW_VERS`/`LOAD_BCM4500` are apparently supplied by `gp8psk-fe.h` or other visible includes, not this header.

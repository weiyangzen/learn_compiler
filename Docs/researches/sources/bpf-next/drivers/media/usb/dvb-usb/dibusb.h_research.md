# Research: sources/bpf-next/drivers/media/usb/dvb-usb/dibusb.h

Source group: `group-002251-254c38939361`
Grouped report: `Docs/researches/groups/group-002251-254c38939361_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/dibusb.h`
- Purpose: protocol/constants header for all `dibusb`-based receivers.
- Important symbols: request opcodes (`DIBUSB_REQ_I2C_READ`, `DIBUSB_REQ_SET_IOCTL`, etc.), IOCTL values, `struct dibusb_state`, `struct dibusb_device_state`, exported helper prototypes, `DEFAULT_RC_INTERVAL`.
- Dependencies: includes `dvb-usb.h`, `dib3000.h`, `dib3000mc.h`, `mt2060.h`; `struct dibusb_state` embeds `struct dib_fe_xfer_ops`.
- Integration role: shared contract between common transport code and the board-specific `mb`/`mc` modules. It defines both USB message ABI and the internal state layout.
- Risks: request constants are firmware ABI; changes would break device communication. `MAX_XFER_SIZE` duplication also exists in `.c`.
- Study notes: read this before `dibusb-common.c`; it explains the wire format and why the common code builds specific bulk messages.

# Research: sources/bpf-next/drivers/media/usb/dvb-usb/digitv.h

Source group: `group-002251-254c38939361`
Grouped report: `Docs/researches/groups/group-002251-254c38939361_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/digitv.h`
- Purpose: protocol and private-state header for `digitv`.
- Important symbols: `struct digitv_state` with `is_nxt6000` and fixed 7-byte send/receive buffers; command constants like `USB_READ_COFDM`, `USB_WRITE_TUNER`, `USB_READ_REMOTE`, `USB_WRITE_REMOTE_TYPE`.
- Dependencies: includes `dvb-usb.h`; constants are consumed by `digitv.c`.
- Integration role: documents the reverse-engineered 7-byte USB control message layout and provides the driver-private buffer/state definition.
- Risks: protocol is reverse engineered and comments admit unknown areas (`USB_DEV_INIT TODO`), so edge behavior may be undocumented.
- Study notes: the header comment is the clearest protocol spec for the driver; use it to decode `digitv_ctrl_msg` call sites.

# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/dvb_usb_urb.c

Source group: `group-002247-51405d1538a4`
Grouped report: `Docs/researches/groups/group-002247-51405d1538a4_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/dvb_usb_urb.c`
- Purpose: generic bulk-control transport wrappers for dvb-usb-v2 and exported locked/unlocked helpers used by many device drivers.
- Important symbols/config: `dvb_usb_v2_generic_io()` sends to `generic_bulk_ctrl_endpoint`, optionally waits `generic_bulk_ctrl_delay`, then receives from `generic_bulk_ctrl_endpoint_response`; exported helpers are `dvb_usbv2_generic_rw{,_locked}` and `dvb_usbv2_generic_write{,_locked}`.
- Dependencies/integration: depends on `dvb_usb_common.h`; consumed by drivers like `af9035.c` and `dvbsky.c` that define their own higher-level message framing atop these bulk primitives.
- Risks: function requires non-null write buffer/length and both endpoint numbers even for pure-write operations; reads do not validate `actual_length == rlen`, only the write side is length-checked.
- Study notes: this file is the transport substrate for all bulk-message drivers in the subset; when a device-specific control path looks opaque, this is usually the last generic layer below it.

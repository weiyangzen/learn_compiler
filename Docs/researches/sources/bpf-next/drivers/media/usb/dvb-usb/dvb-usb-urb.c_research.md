# Research: sources/bpf-next/drivers/media/usb/dvb-usb/dvb-usb-urb.c

Source group: `group-002251-254c38939361`
Grouped report: `Docs/researches/groups/group-002251-254c38939361_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/dvb-usb-urb.c`
- Purpose: generic USB bulk control I/O helpers and transport-stream URB completion plumbing.
- Important symbols: exported `dvb_usb_generic_rw`, `dvb_usb_generic_write`; TS completion callbacks `dvb_usb_data_complete`, `_204`, `_raw`; exported `dvb_usb_adapter_stream_init`, `dvb_usb_adapter_stream_exit`.
- Dependencies: USB bulk API, mutex `usb_mutex`, debug dump helpers, demux software filters, URB helper functions from elsewhere.
- Integration role: provides the common control-message path used by many device drivers and sets up per-frontend data-stream callbacks based on frontend capability flags.
- Risks: `dvb_usb_generic_rw` uses the same endpoint for reply unless `generic_bulk_ctrl_endpoint_response` is set; partial writes map to `-1` rather than a standard errno; caller must serialize correctly and provide valid buffers.
- Study notes: this file explains how the framework separates low-rate control traffic from high-rate TS URBs, and how 188/204/raw payload modes are normalized into demux callbacks.

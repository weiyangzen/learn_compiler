# Research: sources/bpf-next/drivers/media/usb/dvb-usb/dvb-usb-dvb.c

Source group: `group-002251-254c38939361`
Grouped report: `Docs/researches/groups/group-002251-254c38939361_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/dvb-usb-dvb.c`
- Purpose: generic DVB-layer integration for DVB-USB adapters: demux feed start/stop, media-controller setup, DVB adapter registration, frontend registration, and FE wake/sleep wrappers.
- Important symbols: `dvb_usb_ctrl_feed`, `dvb_usb_start_feed`, `dvb_usb_stop_feed`; media-controller helpers; exported `dvb_usb_adapter_dvb_init/exit`, `dvb_usb_adapter_frontend_init/exit`; FE wrappers `dvb_usb_fe_wakeup`, `dvb_usb_fe_sleep`.
- Dependencies: DVB demux/net/frontend APIs, media controller API, USB power control from `dvb-usb-init.c`, URB helpers from `dvb-usb-urb.c`, adapter properties populated by device drivers.
- Integration role: this is the generic runtime that turns a device property description plus frontend/tuner attachments into usable DVB adapters and demux pipelines.
- Risks: feedcount transitions are subtle; stopping the last feed kills URBs before stream disable, starting first feed enables PID parser/streaming before URB submit; frontend init errors after some FEs are registered leave partial success by design.
- Study notes: the most important mental model is that device-specific drivers only provide callbacks and static properties; this file owns the common DVB lifecycle.

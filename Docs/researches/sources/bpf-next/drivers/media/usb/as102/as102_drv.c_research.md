# Research: sources/bpf-next/drivers/media/usb/as102/as102_drv.c

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/as102/as102_drv.c`
- Purpose: top-level AS102 DVB driver logic. It owns module parameters, DVB demux/feed handling, frontend callback glue, stream start/stop policy, and adapter registration.
- Important symbols: module params `dual_tuner`, `fw_upload`, `pid_filtering`, `ts_auto_disable`, `elna_enable`; feed handlers `as102_dvb_dmx_start_feed()` / `as102_dvb_dmx_stop_feed()`; frontend ops bridge `as102_fe_ops`; adapter lifecycle `as102_dvb_register()` / `as102_dvb_unregister()`.
- Dependencies/integration: depends on the USB-layer `as102_usb_driver`, command helpers from `as10x_cmd*`, firmware upload, and a frontend attach routine from `as102_fe.h`. It registers the DVB adapter/demux/frontend and optionally uploads firmware after registration.
- Risks: PID filtering is optional and capped to 16 hardware filters when enabled; otherwise software demux handles up to 256 feeds. Streaming reference counting uses `streaming++/--` under `sem`; incorrect future callers could desynchronize hardware stream state. `try_then_request_module(as102_fw_upload(...), "firmware_class")` is unusual and worth checking if debugging FW load timing.
- Study notes: `ts_auto_disable` changes semantics materially by sending explicit firmware start/stop stream commands around USB URB start/stop; without it, transport state is mostly bus-op driven.

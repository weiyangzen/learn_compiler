# Research: sources/bpf-next/drivers/media/usb/au0828/au0828-dvb.c

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/au0828/au0828-dvb.c`
- Purpose: DVB/ATSC side of AU0828, including frontend attach, transport start/stop, URB streaming, demux registration, and recovery from corrupted USB payloads.
- Important symbols: board-specific demod/tuner configs, `start_urb_transfer()` / `stop_urb_transfer()`, `urb_completion()`, feed handlers `au0828_dvb_start_feed()` / `stop_feed()`, restart worker `au0828_restart_dvb_streaming()`, and `au0828_set_frontend()` wrapper.
- Dependencies/integration: uses bridge register writes from core to control transport, attaches frontends/tuners over I2C, and feeds MPEG TS into `dvb_dmx_swfilter_packets()`.
- Risks: URB completion treats non-`0x47` TS sync at packet start as a hardware-misalignment condition and forces restart; this is useful recovery logic but could mask deeper transport issues. Buffer ownership depends on `preallocate_big_buffers`, making memory behavior module-parameter sensitive.
- Study notes: transport is bulk endpoint `0x83`; `au0828_start_transport()`/`stop_transport()` write bridge registers `0x608`-`0x60b` directly before/after URB submission.

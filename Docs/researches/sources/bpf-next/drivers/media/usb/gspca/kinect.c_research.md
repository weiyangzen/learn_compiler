# Research: sources/bpf-next/drivers/media/usb/gspca/kinect.c

Source group: `group-002256-93593ba3bfa8`
Grouped report: `Docs/researches/groups/group-002256-93593ba3bfa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/kinect.c`
- Purpose: GSPCA driver for Kinect camera endpoints, supporting either RGB/IR video or depth mode based on module parameter `depth_mode`.
- Important symbols: `send_cmd` builds/parses Kinect control packets with `cam_hdr`; `write_register` wraps register write commands; `sd_start_video` and `sd_start_depth` program format/resolution/FPS registers and enable the selected stream; `sd_pkt_scan` uses stream-specific flags to delineate `FIRST/INTER/LAST` packets.
- Dependencies/integration: Integrates as a normal GSPCA subdriver with different `sd_desc`/mode tables for video vs depth; uses direct USB vendor control transfers instead of `gspca_dev->usb_buf`.
- Risks: Very protocol-specific; many writes ignore failure returns in startup paths; packet scanner trusts a 12-byte header and only logs unknown flags; mode choice is global module state, not per-device.
- Study notes: Mode `.priv` bitmasks encode resolution, pixel format, and FPS hints compactly.

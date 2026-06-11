# Research: sources/bpf-next/drivers/media/usb/gspca/vicam.c

Source group: `group-002263-81a228bc1599`
Grouped report: `Docs/researches/groups/group-002263-81a228bc1599_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/vicam.c`
- Purpose: GSPCA subdriver for ViCam devices that require firmware upload and use synchronous bulk frame reads driven from a workqueue rather than normal isochronous packet parsing.
- Important symbols/configuration: `VICAM_FIRMWARE` names the required Intel HEX firmware blob; `struct sd` adds `work_struct`; `vicam_mode[]` exposes raw Bayer (`V4L2_PIX_FMT_SGRBG8`) modes; `HEADER_SIZE` strips a fixed 64-byte per-frame prefix.
- Dependencies: relies on firmware helpers (`request_ihex_firmware`, `ihex_next_binrec`), GSPCA control storage (`gspca_dev->exposure`, `gain`), bulk USB reads, and a scheduled worker `vicam_dostream()` for streaming.
- Integration role: `sd_init()` uploads firmware records via vendor request `0xff`; `sd_start()` powers the camera and schedules the worker; `vicam_read_frame()` builds a 16-byte command from current mode/exposure/gain, triggers capture with request `0x51`, then bulk-reads one full frame; `sd_stop0()` flushes the worker and powers off.
- Risks: streaming is serialized through a workqueue, so failures break the capture loop entirely; exposure semantics are unusual, switching between “partial-frame exposure” and “frame-rate modification”; frame handling assumes a constant 64-byte header and ignores the footer; `citrol` writes are read indirectly during capture rather than pushed through explicit callbacks.
- Study notes: this driver is structurally different from most GSPCA drivers because frame acquisition is pull-based and synchronous; the most important logic lives in `vicam_read_frame()` and the firmware loader, not in packet scan hooks.

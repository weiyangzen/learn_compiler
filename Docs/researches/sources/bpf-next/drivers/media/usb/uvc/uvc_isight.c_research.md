# Research: sources/bpf-next/drivers/media/usb/uvc/uvc_isight.c

Source group: `group-002269-bf8817ea13d2`
Grouped report: `Docs/researches/groups/group-002269-bf8817ea13d2_research.md`

## `sources/bpf-next/drivers/media/usb/uvc/uvc_isight.c`
- Purpose: alternate payload decoder for Apple built-in iSight cameras, which are near-UVC but use one header packet per frame instead of per-payload headers.
- Important symbols/configuration: `isight_decode()` detects the proprietary header signature and advances frame state; `uvc_video_decode_isight()` iterates isochronous packets and handles frame transitions via `-EAGAIN`.
- Dependencies: UVC queue/buffer types and general streaming infrastructure from `uvcvideo.h`.
- Integration role: plugs into the generic UVC streaming engine for devices carrying the `UVC_QUIRK_BUILTIN_ISIGHT` quirk.
- Risks: synchronization relies on matching fixed magic bytes and may drop packets until a header is seen; only handles data copy/frame-boundary detection, not metadata.
- Study notes: the header format comment is the key artifact here; the decoder is intentionally minimal and specialized.

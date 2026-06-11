# Research: sources/bpf-next/drivers/media/usb/uvc/uvc_metadata.c

Source group: `group-002269-bf8817ea13d2`
Grouped report: `Docs/researches/groups/group-002269-bf8817ea13d2_research.md`

## `sources/bpf-next/drivers/media/usb/uvc/uvc_metadata.c`
- Purpose: V4L2 metadata-node support for UVC streams, including format negotiation and optional Microsoft XU metadata enablement.
- Important symbols/configuration: `uvc_meta_ioctl_ops` / `uvc_meta_fops`; default format is `V4L2_META_FMT_UVC`; `uvc_meta_detect_msxu()` probes the Microsoft XU metadata control and may set `UVC_QUIRK_MSXU_META`.
- Dependencies: V4L2 meta capture ioctls, vb2, USB/UVC control queries, entity list scanning for the MS XU GUID.
- Integration role: registers a sibling metadata capture node per stream, sharing the underlying video streaming activity; `uvc_meta_init()` computes the device’s supported metadata formats list.
- Risks: metadata streaming is dependent on video streaming but enforced indirectly by queue ops; XU probing mutates device state by sending `SET_CUR`; userspace buffer sizes are clamped only to a minimum here, not validated against any per-device metadata maximum in this file.
- Study notes: this file is largely control-plane code; actual metadata payload production/packing lives elsewhere.

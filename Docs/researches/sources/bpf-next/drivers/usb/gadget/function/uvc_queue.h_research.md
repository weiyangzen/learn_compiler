# Research: sources/bpf-next/drivers/usb/gadget/function/uvc_queue.h

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/uvc_queue.h`
- Purpose: declares the UVC queue/buffer types and queue API used by the V4L2 and streaming layers.
- Important symbols: `enum uvc_buffer_state`, `struct uvc_buffer`, `struct uvc_video_queue`, `UVC_QUEUE_DISCONNECTED`, `UVC_QUEUE_DROP_INCOMPLETE`, `UVC_MAX_FRAME_SIZE`, `UVC_MAX_VIDEO_BUFFERS`.
- Dependencies/integration: exposes a VB2-backed queue (`struct vb2_queue`) plus driver-private tracking (`irqqueue`, `buf_used`, sequence, SG metadata).
- Risks: `buf_used` and buffer state are updated from streaming code under spinlock, so callers must respect locking comments; `req_payload_size` is only meaningful for isoch output.
- Study notes: the header shows the contract boundary cleanly: V4L2 code uses the exported queue ops, while `uvc_video.c` reaches directly into `irqqueue` and `buf_used`.

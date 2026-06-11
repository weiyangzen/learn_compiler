# Research: sources/bpf-next/drivers/media/usb/em28xx/em28xx-vbi.c

Source group: `group-002254-f496231d44ea`
Grouped report: `Docs/researches/groups/group-002254-f496231d44ea_research.md`

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-vbi.c`
- Purpose: VB2 queue operations for raw VBI capture.
- Important symbols: `vbi_queue_setup()`, `vbi_buffer_prepare()`, `vbi_buffer_queue()`, and exported `em28xx_vbi_qops`.
- Dependencies/integration: uses `struct em28xx_v4l2` dimensions from `dev->v4l2`; queues buffers onto `dev->vbiq.active`; delegates actual start/stop and data movement to [em28xx-video.c](sources/bpf-next/drivers/media/usb/em28xx/em28xx-video.c).
- Risks/study notes: intentionally thin; it only sizes and enqueues buffers. All real framing semantics live in the analog URB parser, so VBI behavior must be studied together with `process_frame_data_em28xx()` and `em28xx_copy_vbi()` in the video file.

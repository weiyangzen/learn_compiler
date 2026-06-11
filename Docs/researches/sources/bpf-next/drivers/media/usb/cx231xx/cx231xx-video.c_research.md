# Research: sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-video.c

Source group: `group-002246-e1ea7a440301`
Grouped report: `Docs/researches/groups/group-002246-e1ea7a440301_research.md`

## `sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-video.c`
- Purpose: main analog V4L2 implementation for cx231xx: video/VBI/radio device registration, vb2 queue ops, USB payload parsing, format/standard/input/tuner IOCTLs, and open/close lifecycle.
- Important symbols/functions: single supported pixel format table (`V4L2_PIX_FMT_YUYV` only); parser helpers `cx231xx_find_next_SAV_EAV()`, `cx231xx_get_video_line()`, `cx231xx_copy_video_line()`, `cx231xx_do_copy()`; queue ops `cx231xx_video_qops`; registration entrypoint `cx231xx_register_analog_devices()`.
- Dependencies: wide coupling to `cx231xx.h`, `cx231xx-vbi.h`, vb2/v4l2 core, media-controller APIs, USB URBs, tuner/cx25840 subdev calls, and board/model constants.
- Integration role: this is the bridge from hardware streams to user-visible `/dev/video*`, `/dev/vbi*`, and `/dev/radio*` nodes; it also wires `cx231xx_vbi_qops` from the VBI module into the VBI device.
- Risks: same short-packet boundary-copy risk as VBI (`memcpy(... buffer_size - 4 ...)` after only checking `actual_length > 0`); `cx231xx_do_copy()` silently drops out-of-bounds copies by returning `0`, while caller-side state still advances; there is also substantial duplication with VBI parsing/error-report code.
- Study notes: fielded video is stored with field 2 offset by one line (`_line_size`) and then every completed line advances by `2 * _line_size`; VBI uses raw `memcpy`, while video uses `cx231xx_swab()` to byte-swap UYVY words into the destination.

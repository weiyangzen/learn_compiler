# Research: sources/bpf-next/drivers/media/usb/usbtv/usbtv-video.c

Source group: `group-002269-bf8817ea13d2`
Grouped report: `Docs/researches/groups/group-002269-bf8817ea13d2_research.md`

## `sources/bpf-next/drivers/media/usb/usbtv/usbtv-video.c`
- Purpose: V4L2 capture pipeline for USBTV007, including norm/input selection, frame assembly from isochronous chunks, controls, and vb2 queue handling.
- Important symbols/configuration: `norm_params[]` maps TV standards to `720x480` or `720x576`; `usbtv_select_norm()` and `usbtv_select_input()` push large reverse-engineered register tables; `usbtv_chunk_to_vbuf()` reconstructs interlaced YUYV frames from `USBTV_CHUNK` pieces; `usbtv_vb2_ops`, `usbtv_ioctl_ops`, and `usbtv_ctrl_ops` define the userspace API.
- Dependencies: V4L2 core/ioctls/controls, videobuf2-vmalloc, USB isochronous URBs, shared `usbtv_set_regs()`, and audio suspend/resume helpers during capture start.
- Integration role: `usbtv_video_init()` initializes queue, controls, V4L2 device, and video node; `usbtv_start()` switches USB altsettings, programs capture registers, then submits `USBTV_ISOC_TRANSFERS` URBs; `usbtv_image_chunk()` fills queued vb2 buffers and completes them on frame boundaries.
- Risks: frame completion depends on chunk headers and `odd`/`last_odd` transitions, so malformed streams can silently drop or mark buffers error; many hardware register writes are undocumented; `usbtv_s_ctrl()` performs read-modify-write over vendor control messages and is sensitive to device response correctness.
- Study notes: the core data-path logic is `usbtv_iso_cb()` -> `usbtv_image_chunk()` -> `usbtv_chunk_to_vbuf()`. The comments around chunk geometry are essential for understanding the unusual 1.5-chunk-per-line packing.

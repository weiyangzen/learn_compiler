# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-ioctl.c

Source group: `group-002272-7d3d09e22b14`
Grouped report: `Docs/researches/groups/group-002272-7d3d09e22b14_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-ioctl.c`
- Purpose: central V4L2 ioctl dispatcher, sanitizer, compat marshaller, debug printer, and emulation layer for common ioctl behaviors.
- Important symbols: `v4l2_ioctls[]` metadata table, `__video_do_ioctl()`, `video_usercopy()`, `video_ioctl2()`, `check_fmt()`, `v4l_sanitize_format()`, `check_ext_ctrls()`, `check_array_args()`, `v4l2_translate_cmd()`, many `v4l_*` per-ioctl adapters.
- Dependencies: V4L2 core, control framework, vb2, mem2mem, media controller, compat translation helpers, tracepoints, and `video_device` lock/queue/request infrastructure.
- Integration role: almost every V4L2 device node flows through this file for ioctl ABI handling; it normalizes user input, selects locks, validates capabilities, emulates legacy APIs on top of newer ones, and copies variable-length payloads safely.
- Risks: correctness depends heavily on `v4l2_ioctls[]` flags and per-ioctl clearing rules; mistakes there become ABI bugs. Multi-plane buffers, EDID blobs, ext-controls, and subdev routing all use special array-copy paths. Drivers also receive remapped selection buffer types, so they must not assume `_MPLANE` reaches them unchanged.
- Study notes: good entry points are `video_usercopy()` for user/kernel marshalling, `__video_do_ioctl()` for lock/prio/dispatch flow, and `v4l_enum_fmt()` / `v4l_[gs]_*` helpers for policy decisions layered above driver callbacks.

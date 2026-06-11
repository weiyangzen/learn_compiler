# Research: sources/bpf-next/include/uapi/linux/videodev2.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/videodev2.h`
- Purpose: the core V4L2 userspace ABI header for media/video devices, covering formats, buffers, controls, timings, events, tuner/audio metadata, and ioctl numbers.
- Important symbols/configuration: foundational enums (`v4l2_field`, `v4l2_buf_type`, `v4l2_memory`, colorspace/xfer/ycbcr/quantization enums), format structs (`v4l2_pix_format`, `_mplane`, `v4l2_format`), buffer structs (`v4l2_requestbuffers`, `v4l2_plane`, `v4l2_buffer`, `v4l2_exportbuffer`), control/query structs (`v4l2_control`, `v4l2_ext_control`, `v4l2_queryctrl`, `v4l2_query_ext_ctrl`), event structs, and the large ioctl table (`VIDIOC_*`).
- Dependencies/integration: depends on `linux/compiler.h`, `linux/ioctl.h`, `linux/types.h`, `linux/v4l2-common.h`, and `linux/v4l2-controls.h`; the header is explicitly dual user/kernel facing, with `__KERNEL__` conditionals for timeval/timespec and some enum aliases.
- Integration role: this is the canonical ABI contract between media drivers and applications like capture stacks, encoders/decoders, tuners, and camera frameworks; FOURCC macros and capability bits are the main cross-component vocabulary.
- Risks/study notes: this file is ABI-dense and heavily backward-compatible, so study should focus on negotiation patterns (`QUERYCAP`, `ENUM_FMT`, `TRY_FMT`, `REQBUFS`), packed structs, reserved-zero requirements, multiplanar vs single-plane differences, and legacy/deprecated aliases that still appear in userspace.

# Research: sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/sun4i_v4l2.c

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/sun4i_v4l2.c`
Implements user-facing V4L2 ioctls, file operations, supported formats, and local subdev pad-format handling for Sun4i CSI. Important symbols: single supported format table entry (`MEDIA_BUS_FMT_YUYV8_2X8` to `V4L2_PIX_FMT_YUV420M`), `_sun4i_csi_try_fmt`, capture ioctls, open/release with runtime PM and pipeline PM, and pad ops for the bridge subdev. Dependencies: V4L2 MC helpers, VB2 FOP/ioctl helpers, and the shared `sun4i_csi` state. Risks: format support is intentionally minimal, `s_fmt` does not check `vb2_is_busy`, and sink/source pad format propagation is very loose. Study note: this file defines the effective userspace API surface.

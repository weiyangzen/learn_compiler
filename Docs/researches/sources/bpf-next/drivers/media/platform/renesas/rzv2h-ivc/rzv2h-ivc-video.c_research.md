# Research: sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc-video.c

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc-video.c`
This file implements the VB2-backed V4L2 video-output node that actually feeds buffers and programs AXI/format registers, using `rzv2h_ivc_formats[]` to map userspace fourccs to CSI-2 raw dtypes and media-bus codes. Important flow is `rzv2h_ivc_buf_queue()` -> `rzv2h_ivc_transfer_buffer()` -> IRQ completion via `rzv2h_ivc_buffer_done()`, plus `rzv2h_ivc_format_configure()` and runtime PM/media-pipeline start-stop; study the two-lock scheme (`buffers.lock`, `spinlock`) and `vvalid_ifp` gating, and note the visible sharp edges that `stop_streaming()` ignores the poll result and `try_fmt` looks up `f->fmt.pix.pixelformat` in an mplane ioctl path, which is worth double-checking.

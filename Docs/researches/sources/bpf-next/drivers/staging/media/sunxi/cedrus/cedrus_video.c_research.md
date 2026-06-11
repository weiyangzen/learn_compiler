# Research: sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_video.c

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_video.c`
Owns format enumeration/selection, buffer queue ops, streaming start/stop, per-format size calculation, codec selection from output format, and V4L2 ioctl table for the Cedrus mem2mem video node. Important pieces are `cedrus_formats[]`, `cedrus_prepare_format`, dynamic propagation from OUTPUT to CAPTURE, request-only source queue configuration, and H264/HEVC hold-capture-buffer support. Risks include format-change rules being subtle around dynamic resolution, sizeimage math being part of the userspace ABI, and codec selection implicitly tied only to OUTPUT pixelformat.

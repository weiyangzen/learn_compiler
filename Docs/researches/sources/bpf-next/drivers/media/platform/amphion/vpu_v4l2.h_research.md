# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_v4l2.h

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_v4l2.h`
Public header for the Amphion V4L2 support layer. It exposes buffer/state helpers, format helpers, queue-processing entry points, notification helpers, and `vpu_get_format()` for selecting output vs capture state. Dependencies are implicit on `struct vpu_inst`, `struct vpu_format`, `vb2`, and the V4L2 mem2mem data structures declared elsewhere. Study note: this file is thin, but it marks the API boundary between codec-specific logic and the generic V4L2/m2m path.

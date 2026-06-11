# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-video.h

Source group: `group-002196-5d62f6ac5df9`
Grouped report: `Docs/researches/groups/group-002196-5d62f6ac5df9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-video.h`
Purpose: Shared video-node data structures and operation hooks for CAMSS capture devices.

Important symbols/configuration:
- `struct camss_buffer` extends `vb2_v4l2_buffer` with up to three DMA addresses and queue linkage.
- `struct camss_video_ops` defines the minimal backend contract: `queue_buffer` and `flush_buffers`.
- `struct camss_video` stores the vb2 queue, `video_device`, media pad, active V4L2 format, ops, locks, alignment policy, `line_based` flag, and format table.

Dependencies:
- Depends on V4L2/vb2 headers and `struct camss_format_info` indirectly.

Integration role:
- Used by VFE lines to expose capture nodes and by `camss-video.c` to drive buffer lifecycle.

Risks:
- The interface is intentionally small; backend bugs in queue/flush semantics are not insulated here.
- `addr[3]` limits supported plane count to three.

Study notes:
- This header is a compact summary of the userspace-visible video-node abstraction inside CAMSS.

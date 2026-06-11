# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_video.h

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_video.h`
Video-node data structures: `vsp1_vb2_buffer` wraps vb2 buffers with queued linkage and resolved DMA addresses, while `vsp1_video` binds a video device to a single RWPF plus queue and IRQ-side buffer list state. This header is the boundary between userspace-facing V4L2 nodes and the internal pipeline; the key study note is that queueing is per-video-node but frame sequencing comes from the shared pipeline object.

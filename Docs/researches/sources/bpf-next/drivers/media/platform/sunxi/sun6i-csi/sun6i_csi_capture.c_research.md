# Research: sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_capture.c

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_capture.c`
Implements the Sun6i capture video node, supported pixel formats, register configuration, VB2 queueing, and media-link validation. Important symbols: `sun6i_csi_capture_formats[]` and `..._matches[]`, `sun6i_csi_capture_configure`, state machine (`pending/current/complete`) updated by VSYNC and frame-done interrupts, queue ops, V4L2 ioctls/FOPs, and `sun6i_csi_capture_link_validate` enforcing no scaling/cropping and input/output format compatibility. Dependencies: bridge helpers, regmap, V4L2 format metadata, VB2 DMA-contig, media controller. Risks: queue is single-plane at VB2 level while some formats imply internal multi-plane layout packed into one allocation; JPEG and tiled NV12 special-casing deserve careful validation. Study note: synchronization is split between FD incrementing `sequence` and VSYNC swapping buffers.

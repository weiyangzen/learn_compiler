# Research: sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/Makefile

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/Makefile`
Builds the `sun4i-csi.o` composite from `sun4i_csi.o`, `sun4i_dma.o`, and `sun4i_v4l2.o`, gated by `CONFIG_VIDEO_SUN4I_CSI`. This cleanly separates probe/core, DMA/VB2 flow, and V4L2/media-node handling. Study note: object split matches runtime layering.

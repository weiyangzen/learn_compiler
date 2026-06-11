# Research: sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/Kconfig

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/Kconfig`
Defines `CONFIG_VIDEO_SUN8I_ROTATE` for the Allwinner DE2 rotation mem2mem unit. Dependencies match the deinterlacer pattern: V4L mem2mem, clocks/reset/OF/PM, VB2 DMA-contig, and mem2mem device core. Integration role: standalone transform engine exposed as a V4L2 mem2mem node.

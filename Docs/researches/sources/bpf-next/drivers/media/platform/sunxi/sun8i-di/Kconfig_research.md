# Research: sources/bpf-next/drivers/media/platform/sunxi/sun8i-di/Kconfig

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-di/Kconfig`
Defines `CONFIG_VIDEO_SUN8I_DEINTERLACE` for the Sun8i deinterlacer/scaler mem2mem engine. Dependencies require mem2mem V4L2 drivers, clocks/reset/OF/PM, and it selects VB2 DMA-contig plus `V4L2_MEM2MEM_DEV`. Integration role: standalone mem2mem processing node, not part of a media graph pipeline.

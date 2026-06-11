# Research: sources/bpf-next/drivers/media/platform/rockchip/rga/Kconfig

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rga/Kconfig`
Kconfig entry for the Rockchip Raster Graphic Accelerator mem2mem driver, with V4L2 mem2mem/video dependencies and `VIDEOBUF2_DMA_SG`/`V4L2_MEM2MEM_DEV` selects. The main configuration study point is that this driver is SG-backed rather than contiguous-DMA-backed, which explains the descriptor/MMU machinery in `rga-buf.c`.

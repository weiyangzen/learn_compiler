# Research: sources/bpf-next/drivers/media/platform/nvidia/tegra-vde/Kconfig

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/nvidia/tegra-vde/Kconfig`
Kconfig for the Tegra Video Decoder Engine driver. It is a mem2mem/stateless decoder feature depending on `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, and Tegra or `COMPILE_TEST`, and selects DMA-buf/IOMMU/media-controller/SRAM/VB2/H.264/V4L2 mem2mem support. Integration role: this symbol enables the full Tegra VDE decoder stack in the subdirectory. Study note: the selected features show the architecture clearly: stateless H.264 decode with mem2mem queues and optional IOMMU-backed DMA mapping.

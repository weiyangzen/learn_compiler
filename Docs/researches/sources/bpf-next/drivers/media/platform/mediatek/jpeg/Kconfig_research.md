# Research: sources/bpf-next/drivers/media/platform/mediatek/jpeg/Kconfig

Source group: `group-002186-0a832528f715`
Grouped report: `Docs/researches/groups/group-002186-0a832528f715_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/Kconfig`
- Purpose: Kconfig symbol for the MediaTek JPEG codec driver.
- Important configuration: `VIDEO_MEDIATEK_JPEG` depends on V4L2 mem2mem support, MediaTek IOMMU/SMI availability, `VIDEO_DEV`, and `ARCH_MEDIATEK || COMPILE_TEST`; selects `VIDEOBUF2_DMA_CONTIG` and `V4L2_MEM2MEM_DEV`.
- Integration role: enables the JPEG mem2mem device and guarantees contiguous-buffer support required by the hardware path shown in the code.
- Study notes: the dependency stack makes this explicitly a mem2mem codec, not a camera capture driver.

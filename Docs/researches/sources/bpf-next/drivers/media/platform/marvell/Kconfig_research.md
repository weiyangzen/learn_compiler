# Research: sources/bpf-next/drivers/media/platform/marvell/Kconfig

Source group: `group-002186-0a832528f715`
Grouped report: `Docs/researches/groups/group-002186-0a832528f715_research.md`

## `sources/bpf-next/drivers/media/platform/marvell/Kconfig`
- Purpose: Kconfig entry points for Marvell platform camera drivers.
- Important configuration: `VIDEO_CAFE_CCIC` depends on `PCI && I2C && VIDEO_DEV && COMMON_CLK`; `VIDEO_MMP_CAMERA` depends on `I2C && VIDEO_DEV && COMMON_CLK` plus `ARCH_MMP || COMPILE_TEST`; both select async V4L2 and multiple vb2 backends.
- Integration role: exposes two platform frontends that both reuse `mcam-core`.
- Study notes: selecting all three vb2 backends is deliberate because `mcam-core` can switch among vmalloc, DMA-contig, and DMA-SG depending on platform/runtime settings.

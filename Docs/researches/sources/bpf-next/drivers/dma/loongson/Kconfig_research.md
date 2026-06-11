# Research: sources/bpf-next/drivers/dma/loongson/Kconfig

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/loongson/Kconfig`
- Purpose: build-time selection for three Loongson DMA controller drivers.
- Important symbols/configuration: `CONFIG_LOONGSON1_APB_DMA`, `CONFIG_LOONGSON2_APB_DMA`, `CONFIG_LOONGSON2_APB_CMC_DMA`; all select `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS`; architecture-gated by Loongson machine configs or `COMPILE_TEST`.
- Dependencies/integration/risk/study notes: integration is purely configuration/build; study note is that Loongson-2 has two distinct DMA implementations here, one single-channel APB DMA and one multi-channel chain DMA.

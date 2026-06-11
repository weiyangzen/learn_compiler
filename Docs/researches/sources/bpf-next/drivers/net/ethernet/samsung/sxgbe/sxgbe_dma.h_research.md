# Research: sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_dma.h

Source group: `group-002634-11f2744ff1c7`
Grouped report: `Docs/researches/groups/group-002634-11f2744ff1c7_research.md`

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_dma.h`
- Purpose: declarations for the SXGBE DMA ops contract and related constants.
- Important symbols: PBL shift constants, `DEFAULT_DMA_PBL`, and `struct sxgbe_dma_ops`.
- Dependencies: DMA address type and `struct sxgbe_extra_stats`.
- Integration role: the shared interface between caller code and `sxgbe_dma.c`.
- Risks: the `cha_init` prototype names `t_rzie` while the implementation uses `t_rsize`; harmless at compile time but signals low polish; include guard ends with a mismatched comment `__SXGBE_CORE_H__`.
- Study notes: this header is thin; most useful detail is the expected operation surface the main driver relies on.

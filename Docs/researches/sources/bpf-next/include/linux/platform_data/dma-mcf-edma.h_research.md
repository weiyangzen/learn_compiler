# Research: sources/bpf-next/include/linux/platform_data/dma-mcf-edma.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/dma-mcf-edma.h`
- Platform-data header for ColdFire eDMA.
- Important symbols: exported filter helper `mcf_edma_filter_fn()`, `MCF_EDMA_FILTER_PARAM(ch)`, and `struct mcf_edma_platform_data` with channel count plus DMA slave map table.
- Dependency is a forward-declared `struct dma_slave_map`.
- Integration role: provides static channel/slave mapping used by the eDMA engine and its clients.
- Risks/study notes: `MCF_EDMA_FILTER_PARAM(ch)` casts an integer channel to `void *`, so consumer/producer agreement on pointer-sized integer transport is assumed.

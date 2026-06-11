# Research: sources/bpf-next/include/linux/platform_data/dma-hsu.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/dma-hsu.h`
- Minimal platform-data definition for High Speed UART DMA.
- Important symbols: `struct hsu_dma_slave` with `dma_dev` and `chan_id`.
- Dependency is only a forward-declared `struct device`.
- Integration role: associates an HSU client with a specific DMA controller instance and channel ID.
- Risks/study notes: the interface is intentionally small and rigid; static channel numbering means platform mismatches will fail at runtime rather than compile time.

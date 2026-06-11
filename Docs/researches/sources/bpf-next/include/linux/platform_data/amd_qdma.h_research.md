# Research: sources/bpf-next/include/linux/platform_data/amd_qdma.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/amd_qdma.h`
Platform-data header for AMD QDMA DMA-engine integration. It defines queue matching info (`qdma_queue_info.dir`, cast via `QDMA_FILTER_PARAM`) and `qdma_platdata` with MM-channel count, first IRQ index, slave map, and DMA device pointer. Dependencies are the DMAengine API and `dma_slave_map`; study risk is loose typing through `void *` filter parameters and the assumption that platform-provided queue counts and IRQ base align with hardware instantiation.

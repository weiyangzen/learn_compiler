# Research: sources/bpf-next/drivers/dma-buf/heaps/Kconfig

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/heaps/Kconfig`
- Purpose: declares concrete DMA-heap backends.
- Key symbols/config: `DMABUF_HEAPS_SYSTEM` for buddy-backed heap and `DMABUF_HEAPS_CMA` for CMA-backed heap.
- Dependencies/integration: both depend on `DMABUF_HEAPS`; CMA heap also depends on `DMA_CMA`.
- Risks/study notes: help text frames system heap as the default safe choice and CMA heap as topology-dependent contiguous memory.

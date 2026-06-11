# Research: sources/bpf-next/drivers/dma-buf/heaps/Makefile

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/heaps/Makefile`
- Purpose: builds concrete heap backends under the heap framework.
- Key symbols/config: `system_heap.o` under `CONFIG_DMABUF_HEAPS_SYSTEM`; `cma_heap.o` under `CONFIG_DMABUF_HEAPS_CMA`.
- Dependencies/integration: matches the Kconfig split exactly.
- Risks/study notes: no common helper object here; each heap fully implements its own exporter ops.

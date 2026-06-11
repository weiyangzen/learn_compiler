# Research: sources/bpf-next/drivers/dma-buf/heaps/cma_heap.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/heaps/cma_heap.c`
- Purpose: implements a DMA-BUF exporter backed by CMA-allocated physically contiguous pages.
- Key symbols/config: `struct cma_heap`, `struct cma_heap_buffer`, per-attachment `struct dma_heap_attachment`, exporter ops `cma_heap_buf_ops`, allocator `cma_heap_allocate()`, heap registration helpers `__add_cma_heap()` and `add_cma_heaps()`.
- Dependencies/integration: depends on CMA APIs, DMA-BUF exporter callbacks, SG-table mapping, `vm_fault` insertion, and generic DMA-heap registration.
- Risks/study notes: allocation zeroes pages manually and aborts on fatal signals during highmem clearing. Attachments prebuild SG tables from the backing page array. CPU access hooks sync mapped attachments and vmap cache. The map path converts any `dma_map_sgtable()` failure to `-ENOMEM`, losing the original errno from the DMA API.

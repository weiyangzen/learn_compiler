# Research: sources/bpf-next/drivers/dma-buf/heaps/system_heap.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/heaps/system_heap.c`
- Purpose: implements a general-purpose DMA-BUF exporter backed by pages from the buddy allocator, with optional confidential-computing shared-memory mode.
- Key symbols/config: `struct system_heap_buffer`, `struct system_heap_priv`, allocation orders `{8,4,0}`, `system_heap_allocate()`, `system_heap_buf_ops`, heap registration in `system_heap_create()`.
- Dependencies/integration: depends on DMA-BUF, DMA mapping, SG tables, `vmap`, page encryption helpers, and the generic DMA-heap framework.
- Risks/study notes: allocation uses large-page-first fallback for IOMMU efficiency and optionally sets `__GFP_ACCOUNT` based on `mem_accounting`. `system_cc_shared` decrypts pages before export and intentionally leaks pages that cannot be re-encrypted on release. Visible asymmetry: map uses `DMA_ATTR_CC_SHARED` when needed, but unmap always passes `0`, which is worth auditing.

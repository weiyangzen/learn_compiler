# Research: sources/bpf-next/drivers/dma-buf/dma-heap.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/dma-heap.c`
- Purpose: implements the generic DMA-heap userspace allocation framework and `/dev/dma_heap/*` char-device plumbing.
- Key symbols/config: `struct dma_heap`, global `heap_list`, `dma_heap_buffer_alloc()`, `dma_heap_ioctl()`, exported `dma_heap_get_drvdata()`, `dma_heap_get_name()`, `dma_heap_add()`.
- Dependencies/integration: depends on DMA-BUF export/fd APIs, char devices, XArray minor allocation, uAPI `DMA_HEAP_IOCTL_ALLOC`, and per-heap `dma_heap_ops.allocate()`.
- Risks/study notes: ioctl handling is size-flexible and zero-fills structure expansion gaps for ABI compatibility. Heap names are checked for uniqueness only after `device_create()`, so duplicate registration does some work before rollback. `mem_accounting` is a module parameter consumed by specific heap implementations.

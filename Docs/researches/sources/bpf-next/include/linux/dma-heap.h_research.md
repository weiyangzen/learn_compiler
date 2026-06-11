# Research: sources/bpf-next/include/linux/dma-heap.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma-heap.h`
Purpose: allocation interface for DMA-BUF heaps. It defines heap exporter ops and minimal heap metadata helpers.

Important symbols: `struct dma_heap_ops`, `struct dma_heap_export_info`, `dma_heap_get_drvdata()`, `dma_heap_get_name()`, `dma_heap_add()`, and global `mem_accounting`. Dependencies are small here, but the `allocate` op returns a `struct dma_buf *`.

Integration role: heap implementations register named allocators, and callers receive dma-bufs from heap-specific allocation policy. Risk is that only allocation is modeled here; lifetime and buffer semantics come from dma-buf, so implementers must bridge both APIs correctly.

Study notes: this header is deliberately thin; the real complexity is inherited from `dma-buf.h`.

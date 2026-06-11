# Research: sources/bpf-next/include/linux/dma-buf.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma-buf.h`
Purpose: central shared-buffer framework API. It defines exporter ops, the `struct dma_buf` object, attachment/importer interfaces, export metadata, and all core attach/map/CPU-access/vmap/file-descriptor helpers.

Important symbols: `struct dma_buf_ops`, `struct dma_buf`, `struct dma_buf_attach_ops`, `struct dma_buf_attachment`, `struct dma_buf_export_info`, `DEFINE_DMA_BUF_EXPORT_INFO`, `get_dma_buf()`, `dma_buf_is_dynamic()`, and the long set of `dma_buf_*` functions. Dependencies span files, scatterlists, reservation objects, fences, waitqueues, P2PDMA, memory mapping, and generic devices.

Integration role: exporters publish sharable buffers; importers attach devices, map attachments, synchronize CPU access, and obey `dma_resv` fencing rules. Risks are mostly lifecycle and synchronization complexity: optional vs mandatory ops differ, dynamic importers must hold `dma_resv` locks for map/unmap, mmap coherence is delegated to exporter policy, and several comments warn about buffer moves, pinning, peer-to-peer restrictions, and implicit sync semantics.

Study notes: the comments are the API contract. In practice, understanding `resv`, `attach`/`pin`/`map_dma_buf`, and CPU-access callbacks is necessary before reading implementations.

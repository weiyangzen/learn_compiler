# Research: sources/bpf-next/include/linux/dm-io.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dm-io.h`
Purpose: low-level multi-region I/O interface for device-mapper components. It abstracts sync/async I/O over several memory representations.

Important symbols: `struct dm_io_region`, `struct page_list`, `enum dm_io_mem_type`, `struct dm_io_memory`, `struct dm_io_notify`, `struct dm_io_request`, `dm_io_client_create()/destroy()`, and `dm_io()`. Dependencies include block-layer op flags, pages, bios, and DMA-like scatter/gather concepts.

Integration role: DM internals submit I/O against one or more regions using page lists, bios, virtual memory, or kernel memory buffers, optionally with per-client mempools. Risk areas: callback error reporting is via region-bitsets, and the union-based memory description requires the caller to align `type`, `offset`, and `ptr` correctly.

Study notes: this header is intentionally generic; most policy lives in the caller that prepares `dm_io_request`.

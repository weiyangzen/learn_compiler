# Research: sources/bpf-next/net/xdp/xsk_buff_pool.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/xdp/xsk_buff_pool.c`
- Purpose: buffer-pool creation, device assignment, DMA mapping, free-list management, RX buffer allocation, and deferred pool teardown for AF_XDP.
- Important symbols/config: `xp_create_and_assign_umem()` builds a pool over UMEM and queue objects; `xp_assign_dev()` negotiates copy vs zero-copy and calls driver `ndo_bpf(XDP_SETUP_XSK_POOL)`; `xp_alloc()`/`xp_alloc_batch()` source RX buffers from the fill ring and reuse lists; `xp_dma_map()`/`xp_dma_unmap()` maintain per-netdev DMA mappings reusable across shared pools.
- Dependencies/integration: central bridge between UMEM, socket queues, device queue registration, and driver DMA/zero-copy support.
- Risks/study notes: many invariants depend on chunk alignment, contiguous-page detection for unaligned mode, and correct device teardown ordering; copy-mode fallback is automatic unless zero-copy was forced.

# Research: sources/bpf-next/mm/dmapool.c

Source group: `group-003997-2aa900ba817b`
Grouped report: `Docs/researches/groups/group-003997-2aa900ba817b_research.md`

## `sources/bpf-next/mm/dmapool.c`
Purpose: coherent DMA small-block allocator. It obtains coherent DMA pages from `dma_alloc_coherent()`, subdivides them into fixed-size blocks, and manages a global free-list per pool.

Important symbols/configuration:
- `struct dma_pool` tracks page list, free-block list (`next_block`), usage counters, device, geometry (`size`, `allocation`, `boundary`), and sysfs linkage.
- `struct dma_page` is per-coherent-allocation metadata; `struct dma_block` is the in-band free-list node.
- `dma_pool_create_node()` normalizes `size`, `align`, `boundary`, creates the pool, and registers device sysfs state.
- `DMAPOOL_DEBUG` enables poison checking and double-free / bad-DMA validation.

Dependencies/integration:
- Relies on DMA API (`dma_alloc_coherent`, `dma_free_coherent`) and device-managed resource API for `dmam_pool_*`.
- Publishes per-device pool info through `dev->dma_pools` and `DEVICE_ATTR_RO(pools)`.
- Uses `spin_lock_irqsave()` for allocator fast path and `mutex`es for global registration/sysfs serialization.

Risks:
- `pool_initialise_page()` assumes at least one block fits and dereferences `last`; pool creation constraints make that true, but it is an implicit invariant.
- Double-free / invalid free detection is debug-conditional; non-debug mode mostly trusts callers.
- `dma_pool_destroy()` warns but intentionally leaks coherent memory if `nr_active` is nonzero, prioritizing safety over forced teardown.

Study notes:
- Free blocks are tracked globally across pages, not per-page; page lifetime is managed separately by `nr_active` and page list.
- Boundary handling is implemented during subdivision by skipping offsets that would straddle `pool->boundary`.
- Managed wrappers are thin devres adapters over unmanaged pool lifecycle.

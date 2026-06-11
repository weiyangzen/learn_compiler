# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/pin_system.c

Source group: `group-001983-37dc663a66a9`
Grouped report: `Docs/researches/groups/group-001983-37dc663a66a9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/pin_system.c`
- Purpose: implements system-memory page pinning and caching for user SDMA requests, using an MMU-notifier-backed RB tree to reuse pinned ranges across packet construction.
- Important symbols/config: `struct sdma_mmu_node` ties an `mmu_rb_node` to pinned `struct page **`, page count, and owning packet queue. `hfi1_init_system_pinning()` registers `sdma_rb_ops`; `get_system_cache_entry()` finds or inserts page-aligned cache entries; `hfi1_add_pages_to_sdma_packet()` walks iovecs and converts them into SDMA page mappings.
- Dependencies/integration: depends on the MMU RB subsystem (`hfi1_mmu_rb_*`), user page pin/release helpers (`hfi1_acquire_user_pages`, `hfi1_release_user_pages`), SDMA descriptor construction (`sdma_txadd_page`), and queue accounting (`pq->n_locked`). The `sdma_mmu_rb_node_get/put` callbacks hand cache-entry lifetime to SDMA descriptors until transmit completion.
- Risks: lifetime rules are subtle. The code intentionally takes an extra “safety” `kref` when fetching or inserting RB nodes so invalidation cannot free a node before `sdma_desc` ownership is established. Cache fragmentation is handled by prepending new nodes, so partial overlaps are expected. Eviction is page-count based, not byte-range or LRU-aware in this file.
- Study notes: the main flow is `add_system_iovec_to_sdma_packet()` -> `get_system_cache_entry()` -> `add_mapping_to_sdma_packet()`. Read the comments around `kref_get()`/`kref_put()` carefully; they explain the concurrency contract better than the helper names alone.

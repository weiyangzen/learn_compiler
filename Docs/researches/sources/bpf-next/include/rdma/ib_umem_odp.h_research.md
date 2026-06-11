# Research: sources/bpf-next/include/rdma/ib_umem_odp.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/ib_umem_odp.h`
Purpose: on-demand paging extension of `ib_umem`, adding MMU interval notifier and HMM DMA mapping state. Important symbols: `struct ib_umem_odp` with `mmu_interval_notifier`, `hmm_dma_map`, `umem_mutex`, `npages`, `is_implicit_odp`, `page_shift`; inline helpers `to_ib_umem_odp()`, `ib_umem_start/end()`, `ib_umem_odp_num_pages()`; and config-gated allocation/map/unmap/release APIs. Dependencies/integration: builds directly on `ib_umem.h`, `ib_verbs.h`, and `linux/hmm-dma.h`, placing it at the memory-faulting / invalidation boundary between MM and RDMA drivers. Risks are concurrency around notifier-driven invalidation versus DMA map state, special semantics for implicit ODP anchors, and compile-time `-EINVAL` stubs when ODP is absent; study note: the `umem_mutex` comment is the clearest description of the synchronization model visible here.

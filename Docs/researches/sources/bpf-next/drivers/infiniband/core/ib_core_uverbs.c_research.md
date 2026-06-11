# Research: sources/bpf-next/drivers/infiniband/core/ib_core_uverbs.c

Source group: `group-001966-cf0772dac51c`
Grouped report: `Docs/researches/groups/group-001966-cf0772dac51c_research.md`

## `sources/bpf-next/drivers/infiniband/core/ib_core_uverbs.c`
- Purpose: shared uverbs mmap infrastructure for mapping device memory into userspace and tracking those mappings across hot-unplug/disassociation.
- Important symbols/configuration: `rdma_umap_priv_init()`, `rdma_user_mmap_io()`, mmap entry lookup helpers, `rdma_user_mmap_entry_insert[_range]()`, `rdma_user_mmap_entry_remove()`, `rdma_user_mmap_entry_put()`, `rdma_udata_to_dev()`.
- Dependencies: `ib_uverbs_file`, `ib_ucontext`, `rdma_user_mmap_entry`, xarray `mmap_xa`, SRCU disassociate lock, DMA-BUF reservation/invalidation for revocation.
- Integration role: providers create `rdma_user_mmap_entry` records, return offsets to userspace, then use these helpers in their `mmap()` path. Core tracks live VMAs so unplug can revoke mappings safely instead of leaving userspace pointing at vanished BAR pages.
- Risks: lifecycle is subtle: `driver_removed`, xarray occupancy across multiple pages, and extra refs for live VMAs must all line up. Drivers must call from the expected locked context (`disassociate_srcu`) and use returned offsets as byte offsets in userspace.
- Study notes: `rdma_user_mmap_entry_insert_range()` reserves contiguous pgoff slots under both `umap_lock` and `xa_lock` to avoid racing allocators. `rdma_user_mmap_entry_free()` erases the entire occupied range only after the final ref drops.

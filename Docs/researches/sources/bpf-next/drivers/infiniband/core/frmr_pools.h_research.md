# Research: sources/bpf-next/drivers/infiniband/core/frmr_pools.h

Source group: `group-001966-cf0772dac51c`
Grouped report: `Docs/researches/groups/group-001966-cf0772dac51c_research.md`

## `sources/bpf-next/drivers/infiniband/core/frmr_pools.h`
- Purpose: internal structure definitions for FRMR pool implementation.
- Important symbols/configuration: `NUM_HANDLES_PER_PAGE`; `struct frmr_handles_page`; `struct frmr_queue` with `pages_list`, `num_pages`, `ci`; `struct ib_frmr_pool` with rb-tree node, queues, spinlock, aging work, `max_in_use`, `in_use`, `pinned_handles`; `struct ib_frmr_pools` with global rb-root, rwlock, ops, workqueue, aging period.
- Dependencies: public FRMR key/ops types from `<rdma/frmr_pools.h>`, kernel rb-tree, workqueue, page size.
- Integration role: shared private ABI between `frmr_pools.c` and any core code that needs `device->frmr_pools` internals.
- Risks: queue depth mixes `u32 num_pages` with `unsigned long ci`; size assumptions depend on page-sized packing. No embedded lifetime guard beyond caller discipline.
- Study notes: handle storage is page-backed but logically LIFO within queues; pool identity is entirely in `struct ib_frmr_key`.

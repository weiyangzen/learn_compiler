# Research: sources/bpf-next/drivers/dma-buf/sw_sync.c

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma-buf/sw_sync.c`
- Purpose: debugfs-backed software sync-timeline implementation for validation/testing of `dma_fence`/`sync_file`; key pieces are `sync_timeline_create()`, `sync_pt_create()`, `sync_timeline_signal()`, `timeline_fence_ops`, and ioctls `SW_SYNC_IOC_CREATE_FENCE`, `SW_SYNC_IOC_INC`, `SW_SYNC_GET_DEADLINE`.
- Dependencies/integration: builds on `sync_debug.h`, `sync_trace.h`, `sync_file_create()`, and generic fence APIs; `sw_sync_debugfs_fops` is exported for `sync_debug.c`. Risks/study notes: explicitly taints the kernel because user-created fences can deadlock drivers, deadline state is stored in a user flag bit, and same-seqno fence creation can reuse an existing fence object instead of allocating a new one.

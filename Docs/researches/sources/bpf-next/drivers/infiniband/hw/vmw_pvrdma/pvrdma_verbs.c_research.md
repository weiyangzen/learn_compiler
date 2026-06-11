# Research: sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_verbs.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_verbs.c`
Purpose: RDMA verbs glue outside CQ/QP/SRQ/MR-specific files: device/port queries, GID/P_Key access, ucontext/UAR handling, mmap, PD lifecycle, and address-handle management.

Important symbols: `pvrdma_query_device()`, `pvrdma_query_port()`, `pvrdma_query_gid()`, `pvrdma_query_pkey()`, `pvrdma_alloc_ucontext()`, `pvrdma_dealloc_ucontext()`, `pvrdma_mmap()`, `pvrdma_alloc_pd()`, `pvrdma_dealloc_pd()`, `pvrdma_create_ah()`, and `pvrdma_destroy_ah()`.

Dependencies/integration: speaks both to RDMA core and to the backend command path, while also consuming doorbell/UAR state and the cached `sgid_tbl`. This file fills many entries in `ib_device_ops` registered from `pvrdma_main.c`.

Risks/study notes: `pvrdma_query_device()` rejects any non-empty udata lengths, so its ABI is intentionally strict. GID table management is software-cached and updated via bind/unbind commands, so consistency depends on notifier flow and successful command completion.

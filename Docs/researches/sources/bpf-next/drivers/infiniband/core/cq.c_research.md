# Research: sources/bpf-next/drivers/infiniband/core/cq.c

Source group: `group-001965-75400ad5fcf5`
Grouped report: `Docs/researches/groups/group-001965-75400ad5fcf5_research.md`

## `sources/bpf-next/drivers/infiniband/core/cq.c`
Kernel completion queue allocation and polling infrastructure. It wraps device CQ ops with standardized polling contexts, shared CQ pooling, and optional RDMA DIM moderation.

Important symbols and configuration:
- Poll constants: `IB_MAX_SHARED_CQ_SZ`, `IB_POLL_BATCH`, `IB_POLL_BATCH_DIRECT`, IRQ/workqueue budgets, `IB_POLL_FLAGS`.
- DIM support: `rdma_dim_prof[]`, `rdma_dim_init()`, `rdma_dim_destroy()`, `ib_cq_rdma_dim_work()`.
- Polling paths: `__ib_process_cq()`, `ib_process_cq_direct()`, `ib_poll_handler()`, `ib_cq_poll_work()`, and context-specific completion handlers.
- CQ lifecycle: `__ib_alloc_cq()`, `__ib_alloc_cq_any()`, `ib_free_cq()`.
- Shared pool logic: `ib_alloc_cqs()`, `ib_cq_pool_get()`, `ib_cq_pool_put()`, `ib_cq_pool_cleanup()`.

Dependencies and integration role:
- Relies on `ib_device` CQ ops: create/destroy/modify/poll/notify and optional pre/post destroy hooks.
- Uses workqueues, irq_poll, restrack, and tracepoints from `trace/events/rdma_core.h`.
- Provides the common in-kernel CQ abstraction used by upper-layer protocols and drivers.

Risks and study notes:
- Shared CQ pools only apply to non-direct polling contexts; direct polling bypasses automatic scheduling.
- Correctness depends on caller discipline around `usecnt` and `cqe_used`; `ib_free_cq()` asserts both are zero.
- DIM is opt-in and only active when device ops support `modify_cq`; read with the polling handlers to understand moderation feedback.

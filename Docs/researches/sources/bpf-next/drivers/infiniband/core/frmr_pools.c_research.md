# Research: sources/bpf-next/drivers/infiniband/core/frmr_pools.c

Source group: `group-001966-cf0772dac51c`
Grouped report: `Docs/researches/groups/group-001966-cf0772dac51c_research.md`

## `sources/bpf-next/drivers/infiniband/core/frmr_pools.c`
- Purpose: FRMR handle pooling for RDMA MRs, with per-key pools, lazy creation, reuse, pinning targets, and aging/destruction of idle handles.
- Important symbols/configuration: `FRMR_POOLS_DEFAULT_AGING_PERIOD_SECS`; queue helpers `push_handle_to_queue_locked()` / `pop_handle_from_queue_locked()`; `age_pinned_pool()` and delayed work `pool_aging_work`; public API `ib_frmr_pools_init()`, `ib_frmr_pools_cleanup()`, `ib_frmr_pools_set_aging_period()`, `ib_frmr_pools_set_pinned()`, `ib_frmr_pool_pop()`, `ib_frmr_pool_push()`.
- Dependencies: `struct ib_frmr_pool_ops` from the driver for `build_key`, `create_frmrs`, `destroy_frmrs`; `ib_check_mr_access()` validation; rb-tree for pool lookup; single-thread aging workqueue.
- Integration role: attaches to `device->frmr_pools`; pools are keyed by access/ATS/vendor/block-count attributes so repeated MR creation can reuse provider handles instead of recreating FRMRs each time.
- Risks: cleanup explicitly assumes no concurrent FRMR ops, so callers must serialize teardown correctly. Allocation failures happen in atomic context. In `ib_frmr_pools_set_pinned()`, a mid-loop failure after `create_frmrs()` can leave some created handles not queued or destroyed, so partial-leak behavior is worth auditing.
- Study notes: two queues matter: `queue` is hot/free inventory, `inactive_queue` is one aging epoch older. `compare_keys()` intentionally treats some larger `num_dma_blocks` handles as equivalent if within 2x of requested size.

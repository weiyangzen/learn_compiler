# Research: sources/bpf-next/net/rds/ib_rdma.c

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/ib_rdma.c`
- Purpose: IB transport memory-region lifecycle and device/IP association; manages MR pools, ODP MRs, connection-to-device attachment, and pool-wide flushing via `rds_ib_mr_wq`.
- Important symbols: `rds_ib_get_device`/`rds_ib_update_ipaddr` use RCU + refcounts over `rds_ib_devices`; `rds_ib_get_mr` selects pooled FRMR vs ODP (`ODP_ZEROBASED`/`ODP_VIRTUAL`); `rds_ib_flush_mr_pool`, `rds_ib_try_reuse_ibmr`, `rds_ib_free_mr` implement dirty/free/clean MR queues and delayed flush.
- Dependencies/integration/risks: depends on `ib_mr.h`, `rds_single_path.h`, IB DMA APIs, and transport callbacks in `rds.h`; feeds generic RDMA APIs via `get_mr`/`sync_mr`/`free_mr`; risk areas are refcount/RCU correctness, freeing in interrupt context, and page dirtying/unpin accounting during teardown.

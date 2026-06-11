# Research: sources/bpf-next/net/rds/ib_mr.h

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/rds/ib_mr.h`
- Purpose: declarations and shared structures for RDS/IB memory-region pools and MR objects.
- Important symbols: pool sizing constants (`RDS_MR_*`), `enum rds_ib_fr_state`, `struct rds_ib_mr`, `struct rds_ib_frmr`, `struct rds_ib_mr_pool`, and prototypes for pool creation/flush/get/free/sync operations.
- Dependencies: core RDS and IB transport headers.
- Integration role: common type/ABI layer used by `ib.c`, `ib_cm.c`, `ib_frmr.c`, and other IB MR implementation files not shown here.
- Risks and study notes: pool accounting fields (`item_count`, `dirty_count`, `free_pinned`, size thresholds) drive deferred flushing behavior, so tuning or extending MR logic requires understanding these invariants first.

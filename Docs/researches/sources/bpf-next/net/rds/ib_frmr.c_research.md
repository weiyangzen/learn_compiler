# Research: sources/bpf-next/net/rds/ib_frmr.c

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/rds/ib_frmr.c`
- Purpose: FRWR/FRMR-style memory-region allocation, registration, invalidation, reuse, and completion handling for RDS/IB RDMA operations.
- Important symbols: `rds_ib_alloc_frmr()`, `rds_ib_map_frmr()`, `rds_ib_post_reg_frmr()`, `rds_ib_post_inv()`, `rds_ib_mr_cqe_handler()`, `rds_ib_reg_frmr()`, and state transitions through `enum rds_ib_fr_state`.
- Dependencies: MR pool structures from `ib_mr.h`, IB verbs for `IB_WR_REG_MR` and `IB_WR_LOCAL_INV`, connection fastreg counters in `struct rds_ib_connection`, and global `rds_ib_ring_empty_wait`.
- Integration role: low-level machinery behind RDS RDMA memory registration. It feeds lkeys/rkeys to higher-level send/RDMA operations while trying to reuse MRs through pools.
- Risks and study notes: correctness depends on careful ordering between FR state transitions, waitqueues, and fastreg counter updates; registration/invalidation waits are synchronous to avoid races with remote access and teardown; stale MRs are shunted to drop paths instead of reuse.

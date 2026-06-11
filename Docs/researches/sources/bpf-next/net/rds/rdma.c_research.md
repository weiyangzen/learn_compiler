# Research: sources/bpf-next/net/rds/rdma.c

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/rdma.c`
- Purpose: transport-agnostic RDMA memory-region registration/freeing, per-socket MR lookup tree, user page pinning, and control-message parsing for RDMA/atomic operations.
- Important symbols: `__rds_rdma_map` builds `struct rds_mr`, pins pages or falls back to ODP, calls transport `get_mr`, and inserts by `r_key` into `rs_rdma_keys`; `rds_rdma_unuse` enforces use-once/invalidate semantics; `rds_cmsg_rdma_args`, `rds_cmsg_rdma_map`, `rds_cmsg_rdma_dest`, `rds_cmsg_atomic` populate `rm->rdma`/`rm->atomic`.
- Dependencies/integration/risks: bridges socket API structures from `<linux/rds.h>` to transport callbacks in `rds.h`; depends on `message.c` SG allocation and transport `sync_mr`/`free_mr`; risks are long-term page pinning, RB-tree refcount discipline, and ODP fallback behavior differing from traditional GUP-backed mappings.

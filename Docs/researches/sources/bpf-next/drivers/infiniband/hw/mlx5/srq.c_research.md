# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/srq.c

Source group: `group-002001-a1926a7ecc1c`
Grouped report: `Docs/researches/groups/group-002001-a1926a7ecc1c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/srq.c`
- Purpose: verbs-facing SRQ implementation, covering user/kernel SRQ allocation, creation/destruction, query/modify, post-recv, and SRQ event translation.
- Important symbols/configuration: `mlx5_ib_create_srq()`, `mlx5_ib_modify_srq()`, `mlx5_ib_query_srq()`, `mlx5_ib_destroy_srq()`, `mlx5_ib_post_srq_recv()`. User and kernel setup are split in `create_srq_user()` / `create_srq_kernel()`. WQE layout is derived from `max_wr`/`max_sge`, rounded to power-of-two descriptor sizes. Posting receive WRs uses a linked free-list in the WQE `next` segment plus a doorbell counter in `srq->db`.
- Dependencies: `mlx5_cmd_*_srq` helpers from `srq_cmd.c`, ib_umem/user verbs, doorbell mapping/allocation, fragmented buffer helpers, and mlx5 event types.
- Integration role: converts generic SRQ verbs requests into `mlx5_core_srq` objects and local bookkeeping arrays (`wrid`, free-list, WQE counter).
- Risks: queue math is easy to get wrong; free-list corruption would break receive posting. User setup depends on valid umem and doorbell mapping. Tag-matching SRQ creation has extra capability checks and topology-specific fields.
- Study notes: pair this file with `srq_cmd.c`: this file owns software-visible queue bookkeeping, while `srq_cmd.c` owns firmware object encoding.

# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/wr.c

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/wr.c`
- Purpose: main send/receive work-request marshalling for mlx5 IB QPs, including standard send/RDMA WRs, UMR-based MR registration/invalidation, integrity/signature WQEs, and doorbell ringing.
- Important symbols: `mlx5_ib_opcode[]` maps IB opcodes to HW opcodes; `mlx5_ib_post_send()` and `mlx5_ib_post_recv()` are the core entry points; helpers build control/address/data/datagram/ETH/UMR/BSF/PSV segments.
- Dependencies: Linux mlx5 WQE layout types, `wr.h` edge-handling helpers, `umr.h` capability gating, RDMA verbs structs (`ib_send_wr`, `ib_reg_wr`, `ib_sig_attrs`), and various mlx5 HW constants.
- Integration role: sits between RDMA core verbs and SQ/RQ ring buffers; translates abstract WRs into device-specific WQEs, updates SQ bookkeeping, and issues MMIO doorbells via `mlx5r_ring_db()`.
- Risks: many paths depend on exact segment sizing/alignment and edge transitions; integrity registration chains multiple WQEs and fence state; several unsupported or invalid combinations return errors late during posting.
- Study notes: `set_reg_wr()` decides inline-vs-data-seg UMR payload based on `MLX5_IB_SQ_UMR_INLINE_THRESHOLD`; `handle_reg_mr_integrity()` may emit multiple WQEs for one IB WR; `qp->next_fence` carries ordering requirements across posts.

# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/gsi.c

Source group: `group-001999-3fa5c9df49cd`
Grouped report: `Docs/researches/groups/group-001999-3fa5c9df49cd_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/gsi.c`
- Purpose: software wrapper for GSI/QP1 over mlx5 hardware. It owns a hardware receive QP (`rx_qp`), optional per-P_Key/per-LAG transmit UD QPs, and an ordered completion shim so send completions are returned in original WR order.
- Important symbols: `struct mlx5_ib_gsi_wr` stores a shadow CQE/WC plus `completed`; `generate_completions()` drains completed shadow WRs in PI/CI order; `handle_single_completion()` copies HW WC into shadow WC while preserving original `wr_id`; `mlx5_ib_create_gsi()` allocates CQ, outstanding WR ring, and `rx_qp`.
- TX path: `get_tx_qp()` chooses `rx_qp` or a per-index `tx_qps[]`; `mlx5_ib_add_outstanding_wr()` reserves ring slots and installs the CQE callback into `wr->wr_cqe`; `mlx5_ib_gsi_post_send()` silently completes unsupported P_Key/LAG cases via `mlx5_ib_gsi_silent_drop()` instead of hard failing.
- Dependencies/integration: uses RDMA core `ib_create_qp/modify_qp/post_send/post_recv/query_pkey`, device capabilities such as `set_deth_sqpn`, and `mlx5_ib_generate_wc()` to surface completions into the user-visible send CQ. `main.c` schedules `mlx5_ib_gsi_pkey_change()` on P_Key change events.
- Risks: `setup_qp()` jumps to `err_destroy_qp` but only `WARN_ON_ONCE(qp)`; visible code does not destroy the just-created QP on RTS transition failure, so cleanup likely relies on external behavior or this is a leak-prone path. Completion ordering depends on shadow ring correctness under spinlock. Ring full returns `-ENOMEM`, not backpressure.
- Study notes: distinguish `IB_QPT_GSI` from `MLX5_IB_QPT_HW_GSI`; the file is mostly about emulation/policy around QP1, not low-level send WQE construction.

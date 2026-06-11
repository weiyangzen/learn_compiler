# Research: sources/bpf-next/drivers/infiniband/hw/mlx4/qp.c

Source group: `group-001997-eb755accd2fe`
Grouped report: `Docs/researches/groups/group-001997-eb755accd2fe_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx4/qp.c`
Purpose: core mlx4 InfiniBand QP/WQ implementation. It owns QP/WQ creation, destruction, modify/query, send/recv posting, RSS QP setup, special QP handling (SMI/GSI/proxy/tunnel), drain flows, and async event delivery.

- Important symbols: `mlx4_ib_create_qp()`, `mlx4_ib_destroy_qp()`, `mlx4_ib_modify_qp()`, `mlx4_ib_query_qp()`, `mlx4_ib_post_send()`, `mlx4_ib_post_recv()`, `mlx4_ib_create_wq()/modify_wq()/destroy_wq()`, `create_qp_common()`, `create_rq()`, `__mlx4_ib_modify_qp()`, `bringup_rss_rwqs()`, `mlx4_ib_qp_event_init()/cleanup()`.
- Configuration/constants: QP state mappings (`to_mlx4_state()`, `to_ib_qp_state()`), opcode translation table `mlx4_ib_opcode[]`, queue sizing helpers (`set_rq_size`, `set_kernel_sq_size`, `set_user_sq_size`), special queue constants like `MLX4_IB_DEFAULT_SCHED_QUEUE`, `MLX4_IB_MIN_SQ_STRIDE`, `MLX4_RAW_QP_MTU`.
- Dependencies: heavy use of RDMA core types/APIs (`ib_qp`, `ib_wq`, `ib_udata`, AH/GID helpers), mlx4 core resource management (`mlx4_qp_*`, `mlx4_mtt_*`, `mlx4_buf_*`, `mlx4_counter_*`, `mlx4_register_mac/vlan`), DMA/user-memory handling (`ib_umem_get`, doorbells, MTTs), kernel workqueues and locking.
- Integration role: this is the main bridge between RDMA verbs semantics and mlx4 hardware QP context/WQE layout. It also ties QPs to CQs, reset-flow recovery lists, RoCE GID/MAC/VLAN state, RSS receive WQs, and SR-IOV proxy/tunnel behavior.
- Risks: very unwind-heavy resource paths; subtle CQ lock ordering via `mlx4_ib_lock_cqs()`; many hardware-visible memory barriers around WQE construction; user ABI preservation comments in sizing code; special-QP branches are easy regression points; MAC/VLAN candidate commit/rollback logic is stateful and error-prone.
- Study notes: read in layers: sizing/allocation, state machine translation, address-path programming, send/recv WQE building, then RSS/WQ and SR-IOV special cases. Pay attention to where kernel QPs differ from userspace QPs and where “logic state” vs “HW state” diverges for WQs.

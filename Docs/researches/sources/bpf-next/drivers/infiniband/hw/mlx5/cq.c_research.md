# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/cq.c

Source group: `group-001998-a3a7b5ff4adf`
Grouped report: `Docs/researches/groups/group-001998-a3a7b5ff4adf_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/cq.c`
- Purpose: mlx5 IB completion queue implementation for polling, event delivery, creation/destruction, resize, and software-generated completions.
- Important symbols: `mlx5_ib_poll_cq()` is the main CQ polling entry; `mlx5_poll_one()` decodes hardware CQEs into `ib_wc`; `handle_good_req()` and `handle_responder()` map mlx5 opcodes/CQE fields to RDMA work completions; `mlx5_ib_create_cq()` / `mlx5_ib_create_user_cq()` build kernel/user CQs; `mlx5_ib_resize_cq()` handles CQ resize; `mlx5_ib_generate_wc()` queues synthetic completions.
- Dependencies/config: heavy use of mlx5 core command helpers/macros (`MLX5_SET`, `MLX5_ADDR_OF`, `mlx5_core_create_cq`, `mlx5_cq_arm`), RDMA core types (`ib_cq`, `ib_wc`, `ib_umem`), user doorbell mapping via `mlx5_ib_db_map_user()`, and QP/SRQ state from `qp.h`/`srq.h`.
- Integration role: translates hardware CQ state into the verbs-facing completion model, including send/recv, error CQEs, signature errors, CQ moderation, user memory-backed CQs, and async completion callbacks.
- Risks: many concurrency-sensitive paths (`cq->lock`, resize mutex, ownership bits, memory barriers `rmb/wmb`); radix-tree QP lookup assumes CQ/QP teardown ordering; resize path for kernel CQs copies live CQEs and is easy to regress; signature-error path assumes `sig` lookup succeeds after `xa_load()`.
- Study notes: track three completion sources separately: normal CQEs, software-generated `wc_list`, and device-internal-error flush completions; CQE size can be 64 or 128 and several helpers branch on that; user/kernel CQ setup diverges mainly around UMEM/PAS population and doorbell allocation.

# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/aso.c

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/aso.c`
- Purpose: low-level creation and operation of an ASO send queue plus completion queue for firmware “access ASO” transactions.
- Key symbols: private `struct mlx5_aso` tracks CQ/SQ work queues, doorbell mapping, SQN, producer/consumer counters; `mlx5_aso_create_cq()/mlx5_aso_create_sq()` allocate WQs, compose firmware `create_cq`/`create_sq` inputs, and move the SQ to `RDY`; `mlx5_aso_build_wqe()` fills control segment opcode/QPN/object ID; `mlx5_aso_get_wqe()` returns a zeroed cyclic WQE slot; `mlx5_aso_post_wqe()` advances `pc`, updates DB record, and rings UAR with ordering barriers; `mlx5_aso_poll_cq()` consumes one CQE and validates opcode.
- Dependencies/integration/risks: depends on mlx5 queue abstractions, register layouts, timestamp-mode choice from `clock.h`, and direct MMIO doorbells. The code assumes tiny fixed queue sizes (`log_cq_size = 1`, `log_wq_sz = 1`), manual barrier discipline, and synchronous CQ polling; misuse can easily cause CQ overruns or missed completions.

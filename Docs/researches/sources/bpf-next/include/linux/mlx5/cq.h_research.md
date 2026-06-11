# Research: sources/bpf-next/include/linux/mlx5/cq.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/mlx5/cq.h`
Purpose: `mlx5` completion-queue core API, CQ state, moderation/resize controls, and CQE decoding helpers.

Important symbols/configuration:
- `struct mlx5_core_cq` stores CQN, DB records, refcount/free completion, vector/IRQ, callbacks, consumer state, tasklet context, reset notification hooks, and EQ binding.
- CQE syndrome/opcode enums and CQ modify masks/opmods.
- `struct mlx5_cq_modify_params` describes different modify modes, currently mostly resize/moderation plumbing.
- `cqe_sz_to_mlx_sz()`, `mlx5_cq_set_ci()`, `mlx5_cq_arm()`, `mlx5_cq_hold()`, `mlx5_cq_put()` are core inline helpers.
- APIs cover create/destroy/query/modify CQ, moderation, tasklet enqueueing, and debug hooks.

Dependencies: `linux/mlx5/driver.h`, refcount, completion, EQ/CQE types from `mlx5/device.h` transitively, and doorbell MMIO helpers via included stack.

Integration role: central CQ object used across `mlx5` subsystems; it abstracts command-based CQ lifecycle and fast-path arm/CI updates.

Risks:
- Like `mlx4`, CQ doorbell ordering relies on explicit `wmb()`.
- `mlx5_write64()` does not lock on 32-bit; callers must ensure serialization externally.
- Refcount/free completion means lifetime bugs can deadlock teardown or use-after-free callback paths.

Study notes: compared with `mlx4/cq.h`, this header shifts more policy into the common `mlx5_core_cq` object and less into raw hardware-only structs.

# Research: sources/bpf-next/include/linux/mlx5/eq.h

Source group: `group-003785-dbb7fdc68081`
Grouped report: `Docs/researches/groups/group-003785-dbb7fdc68081_research.md`

## `sources/bpf-next/include/linux/mlx5/eq.h`
- Purpose: event queue API for mlx5, covering generic EQ creation/destruction, enable/disable, EQE access, and consumer index maintenance.
- Important symbols/configuration: `MLX5_NUM_CMD_EQE`, `MLX5_NUM_ASYNC_EQE`, and `MLX5_NUM_SPARE_EQE` size command/async/spare queue regions. `struct mlx5_eq_param` packages queue depth, event mask, and bound IRQ. `struct mlx5_nb` wraps a `notifier_block` with an mlx5 event type, and `MLX5_NB_INIT` binds a handler to `MLX5_EVENT_TYPE_*`.
- Dependencies: depends on opaque `struct mlx5_eq`, `struct mlx5_irq`, and `struct mlx5_core_dev`, and on the kernel notifier framework.
- Integration role: provides the low-level EQ control surface used by the core driver to receive firmware events and route them into notifier-based dispatch.
- Risks: `mlx5_eq_update_cc()` documents a strict servicing rule: callers must update the consumer index frequently enough to avoid HCA overflow, and the helper resets the local `cc` accumulator when it reaches the spare threshold. Missing that contract would be a functional bug under interrupt load.
- Study notes: distinguish `mlx5_eq_enable()/disable()` using raw `notifier_block` from `driver.h`’s higher-level mlx5 notifier registration helpers. The `mlx5_nb` wrapper is the small but important bridge between generic Linux notifiers and mlx5 event typing.

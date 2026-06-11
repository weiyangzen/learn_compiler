# Research: sources/bpf-next/include/linux/mlx5/doorbell.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/mlx5/doorbell.h`
Purpose: minimal `mlx5` doorbell MMIO helper.

Important symbols/configuration:
- Doorbell offsets: `MLX5_BF_OFFSET`, `MLX5_CQ_DOORBELL`.
- `mlx5_write64()` performs a raw 64-bit MMIO write on 64-bit, or two 32-bit writes on 32-bit.

Dependencies/integration: used by CQ/WQ posting paths to ring UAR doorbells.

Risks:
- Unlike `mlx4/doorbell.h`, this helper explicitly does no locking on 32-bit; callers must serialize around it themselves.
- The comment notes future desire for relaxed MMIO accessors, so current ordering/performance tradeoffs are deliberate.

Study notes: the contrast with `mlx4` is instructive: same basic hardware need, but `mlx5` pushes locking responsibility entirely to higher layers.

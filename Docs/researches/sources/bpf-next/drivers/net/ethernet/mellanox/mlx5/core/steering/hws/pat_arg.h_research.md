# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pat_arg.h

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pat_arg.h`
- Purpose: declarations for the pattern/argument subsystem.
- Important symbols/config: `enum mlx5hws_arg_chunk_size`, fixed widths (`MLX5HWS_MODIFY_ACTION_SIZE`, `MLX5HWS_ARG_DATA_SIZE`), `struct mlx5hws_pattern_cache`, and the exported APIs for validation, pattern caching, argument allocation, and GTA writes.
- Dependencies/integration: shared by pattern/action code through forward references to `mlx5hws_context` and `mlx5hws_send_engine`.
- Risks/study notes: the chunk-size enum values are logarithmic classes, not byte sizes; callers need to keep “number of actions” versus “data size in bytes” straight when using the helper family.

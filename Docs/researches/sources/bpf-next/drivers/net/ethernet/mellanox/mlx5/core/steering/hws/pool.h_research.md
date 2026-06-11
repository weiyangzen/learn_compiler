# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pool.h

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pool.h`
- Purpose: declares pool/resource/db types and inline helpers.
- Important symbols/config: `mlx5hws_pool_attr` describes pool type, table type, allocator mode, optimization mode, and allocation log size; `struct mlx5hws_pool` stores the backing resource(s), allocator db, lock, and backend function pointers.
- Dependencies/integration: shared by matcher/action/pool code; inline getters expose base IDs for original and mirror resources.
- Risks/study notes: helper naming is counterintuitive: `mlx5hws_pool_empty()` returns `available_elems == 0` and `mlx5hws_pool_full()` returns “all elements available”, so their semantics read inverted relative to common usage.

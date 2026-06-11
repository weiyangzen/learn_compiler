# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/sd.h

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/sd.h`
- Purpose: public internal interface for Socket-Direct helpers and peer iteration macros.
- Key symbols: channel mapping helpers, `mlx5_sd_get_adev/put_adev`, init/cleanup, and `mlx5_sd_for_each_*` macros.
- Dependencies/integration: depends on `struct auxiliary_device` and `mlx5_sd_primary_get_peer`.
- Risks: iteration macros assume `mlx5_sd_primary_get_peer()` semantics and `MLX5_SD_MAX_GROUP_SZ` limit; callers must handle `NULL` returns.
- Study notes: useful for spotting how other code traverses SD peers without knowing storage details.

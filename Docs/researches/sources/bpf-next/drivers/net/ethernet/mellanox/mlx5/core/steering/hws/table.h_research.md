# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/table.h

Source group: `group-002573-6cb0461dc2ae`
Grouped report: `Docs/researches/groups/group-002573-6cb0461dc2ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/table.h`
- Purpose: declares the HWS table object and helper APIs.
- Important symbols: `mlx5hws_default_miss` stores both outbound miss target and inbound sources; `mlx5hws_table` holds FT id/type/level/uid plus matcher/default-miss linkage.
- Configuration helpers: `mlx5hws_table_get_fw_ft_type()` only maps `MLX5HWS_TABLE_TYPE_FDB` to `FS_FT_FDB`; `mlx5hws_table_get_res_fw_ft_type()` selects RX/TX resource FT type for FDB.
- Integration role: shared by table, matcher, and miss-routing code.
- Risks: inline helpers make non-FDB support an explicit `-EOPNOTSUPP`; callers must not assume broader table-type coverage.

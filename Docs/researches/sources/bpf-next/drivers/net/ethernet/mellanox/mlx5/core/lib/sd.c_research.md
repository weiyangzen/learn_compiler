# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/sd.c

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/sd.c`
- Purpose: implements Socket-Direct “combined netdev” support across multiple PFs/host buses, electing a primary device and steering traffic between primary and secondary devices using cross-VHCA flow-table aliasing.
- Key symbols: `struct mlx5_sd`, `mlx5_sd_init/cleanup`, channel-index helpers, `mlx5_sd_get_adev/put_adev`, and private setup stages `sd_init`, `sd_register`, `sd_cmd_set_primary/secondary`.
- Dependencies/integration: requires devcom group coordination, debugfs, `mlx5_cmd_allow_other_vhca_access`, alias-object create/destroy commands, flow steering namespaces, NIC vport SD-group query, and `mlx5_fs_cmd_*` helpers.
- Configuration/details: `MLX5_SD_MAX_GROUP_SZ` is 2, so code currently supports primary + one secondary; group id combines native port num and SD group.
- Risks: multi-device state machine is fragile; cleanup must unwind partially configured secondaries and debugfs; lock ordering between devcom and auxiliary-device locks is explicitly documented and critical; feature silently skips if capability checks fail.
- Study notes: this is one of the strongest integration points in the subset: it ties PCI topology, firmware capabilities, flow steering, device-com grouping, and auxiliary-device exposure together.

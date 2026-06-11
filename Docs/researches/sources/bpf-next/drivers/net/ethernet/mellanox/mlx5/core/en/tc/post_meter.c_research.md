# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_meter.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_meter.c`
- `Purpose:` Builds post-meter steering tables/rules for both rate/color-based policing and MTU-based branch tables.
- `Key symbols:` `struct mlx5e_post_meter_priv`, `mlx5e_post_meter_init()/cleanup()`, `mlx5e_post_meter_get_ft()/get_mtu_true_ft()/get_mtu_false_ft()`.
- `Dependencies / integration:` Uses unmanaged flow tables/groups, attaches either color-matching rules (`metadata_reg_c_5`) or trivial true/false MTU tables, and reuses counters from the underlying meter handle.
- `Risks / study notes:` Rate and MTU implementations have different table topologies; callers must branch on `enum mlx5e_post_meter_type`. Rule destruction order matters because attrs own offload metadata.

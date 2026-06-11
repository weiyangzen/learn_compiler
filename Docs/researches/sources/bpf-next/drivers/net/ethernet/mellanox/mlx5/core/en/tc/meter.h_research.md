# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/meter.h

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/meter.h`
- `Purpose:` Meter-related public types and API.
- `Key symbols:` `enum mlx5e_flow_meter_mode`, `struct mlx5e_flow_meter_params`, `struct mlx5e_flow_meter_handle`, `struct mlx5e_meter_attr`.
- `Dependencies / integration:` Shared by police parsing and post-meter steering code.
- `Risks / study notes:` `mlx5e_flow_meter_get_base_id()` is only meaningful with CLS_ACT enabled; callers must tolerate stubbed `0`.

# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/meter.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/meter.c`
- `Purpose:` Flow-meter infrastructure backing TC police offload, including ASO object management, meter handle caching, stats counters, and parameter encoding.
- `Key symbols:` `mlx5e_tc_meter_modify()`, `mlx5e_tc_meter_get()/put()/update()/replace()`, `mlx5e_flow_meters_init()/cleanup()`, `mlx5e_tc_meter_get_stats()`. Internal ASO object packing uses CIR/CBS mantissa/exponent helpers.
- `Dependencies / integration:` Needs flow-meter ASO general-object capability, PD allocation, `mlx5_aso`, post-action support, and flow counters for act/drop accounting.
- `Risks / study notes:` Meter object lifetime is manual refcounting under `sync_lock`; misuse leaks counters or ASO slots. MTU-based police skips ASO allocation entirely, so code paths diverge significantly between rate and MTU policing.

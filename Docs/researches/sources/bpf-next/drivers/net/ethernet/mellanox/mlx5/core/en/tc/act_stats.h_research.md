# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act_stats.h

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act_stats.h`
- `Purpose:` Public API for action-stat tracking.
- `Key symbols:` create/free/add/del/fill functions for `mlx5e_tc_act_stats_handle`.
- `Dependencies / integration:` Used by TC offload control plane when per-action stats are enabled.
- `Risks / study notes:` The handle is opaque; lifetime must outlive all tracked flows.

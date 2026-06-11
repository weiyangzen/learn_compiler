# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mark.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mark.c`
- `Purpose:` NIC-side `skbedit mark` offload.
- `Key symbols:` `tc_act_can_offload_mark()`, `tc_act_parse_mark()`, `mlx5e_tc_act_mark`.
- `Dependencies / integration:` Writes the mark into `attr->nic_attr->flow_tag` and forwards to destination.
- `Risks / study notes:` Only 16-bit marks are accepted via `MLX5E_TC_FLOW_ID_MASK`; higher bits are rejected.

# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/ptype.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/ptype.c`
- `Purpose:` Parses `skbedit ptype`.
- `Key symbols:` `tc_act_parse_ptype()`, `mlx5e_tc_act_ptype`.
- `Dependencies / integration:` Only sets `parse_state->ptype_host`; used later by redirect-to-ingress internal-port validation.
- `Risks / study notes:` Only `PACKET_HOST` is supported.

# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/vlan_mangle.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/vlan_mangle.c`
- `Purpose:` Implements VLAN VID rewrite via pedit-based mod-header actions.
- `Key symbols:` `mlx5e_tc_act_vlan_add_rewrite_action()`, `tc_act_parse_vlan_mangle()`, `mlx5e_tc_act_vlan_mangle`.
- `Dependencies / integration:` Requires a VLAN match in the flow spec, reuses pedit parsing against `struct vlan_ethhdr`, and resets split bookkeeping for FDB flows.
- `Risks / study notes:` Only VID rewrite is supported; priority change is rejected unless it matches existing match criteria exactly.

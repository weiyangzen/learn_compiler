# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/vlan.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/vlan.c`
- `Purpose:` Parses VLAN push/pop and Ethernet push/pop actions, including helper paths for VLAN netdevices and priority-tag mode.
- `Key symbols:` `parse_tc_vlan_action()`, `mlx5e_tc_act_vlan_add_push_action()`, `mlx5e_tc_act_vlan_add_pop_action()`, `tc_act_parse_vlan()`, `tc_act_post_parse_vlan()`.
- `Dependencies / integration:` Updates `esw_attr` VLAN arrays and action bits, interacts with VLAN rewrite helper in `vlan_mangle.c`, and may replace pop with prio-tag rewrite if FW requires it.
- `Risks / study notes:` `parse_tc_vlan_action()` assumes `parse_state` may be `NULL` in helper paths, so only some cases are safe there. VLAN depth is capped by `MLX5_FS_VLAN_DEPTH`.

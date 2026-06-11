# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_action.c

Source group: `group-002573-6cb0461dc2ae`
Grouped report: `Docs/researches/groups/group-002573-6cb0461dc2ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_action.c`
- Purpose: central SWS action engine: validates action sequences, converts high-level actions into STE action attributes, and allocates/destroys all action object types.
- Important symbols/configuration: `next_action_state` is the domain-specific action legality matrix; `mlx5dr_actions_build_ste_arr()` is the main compiler from action list to STE attributes; factory functions create dest-table, range, reformat, modify-header, VLAN, sampler, vport, ASO, and multidestination actions; `mlx5dr_action_destroy()` unwinds per-type resources.
- Dependencies: `dr_ste` encoding helpers, command layer for flow-table/reformat/modify-header objects, arg/definer managers, domain/vport capabilities, FW multidest/checksum-recalc helpers.
- Integration role: sits between rule API and STE builders. Matchers/rules hand it an ordered action list; it enforces hardware sequencing constraints and fills the per-rule action STE payload.
- Risks: legality is encoded in a giant state table, so regressions are easy if a new action type or capability is added incompletely; checksum-recalc/TTL handling has hidden device-specific workarounds; modify-header conversion enforces field-type, ordering, and paired-action hazards; refcount ownership is nontrivial for nested actions like range and multidest.
- Study notes: read `mlx5dr_actions_build_ste_arr()` first, then the create/destroy families. The most ABI-sensitive pieces are the action-state matrix and SW-to-HW modify-header translation.

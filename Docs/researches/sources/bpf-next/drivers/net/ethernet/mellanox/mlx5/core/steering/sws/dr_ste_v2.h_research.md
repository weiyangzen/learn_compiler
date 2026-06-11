# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v2.h

Source group: `group-002575-5401fc5176e1`
Grouped report: `Docs/researches/groups/group-002575-5401fc5176e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v2.h`
- Purpose: declares v2 modify-header destination field IDs and the corresponding software-to-hardware mapping table.
- Important symbols: `DR_STE_V2_ACTION_MDFY_FLD_*` constants and `dr_ste_v2_action_modify_field_arr[]`.
- Dependencies: requires `struct mlx5dr_ste_action_modify_field` and software field enums from included upstream headers via translation units that include it.
- Integration role: consumed by `ste_ctx_v2` and `ste_ctx_v3` to translate modify-header actions into the correct v2/v3 hardware field encoding.
- Risks: register field IDs differ from v1 in the `REGISTER_*` region (`0x90..0x95` instead of v1’s `0x8c..0x91` layout). Using the wrong table would misdirect metadata writes.
- Study notes: functionally mirrors the v1 array, so comparison against `dr_ste_v1_action_modify_field_arr` quickly reveals hardware numbering changes.

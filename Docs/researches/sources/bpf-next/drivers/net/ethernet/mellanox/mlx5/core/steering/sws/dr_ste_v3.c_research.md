# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v3.c

Source group: `group-002575-5401fc5176e1`
Grouped report: `Docs/researches/groups/group-002575-5401fc5176e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v3.c`
- Purpose: defines a v3 steering context that reuses v1 builders/control logic but swaps in v3 action bitfield layouts for encapsulation, VLAN edits, header insert/remove, and decap-L3 action-list encoding.
- Important symbols: `dr_ste_v3_set_encap()`, `dr_ste_v3_set_push_vlan()`, `dr_ste_v3_set_pop_vlan()`, `dr_ste_v3_set_encap_l3()`, `dr_ste_v3_set_rx_decap()`, `dr_ste_v3_set_insert_hdr()`, `dr_ste_v3_set_remove_hdr()`, `dr_ste_v3_set_action_decap_l3_list()`, `ste_ctx_v3`.
- Dependencies: includes `dr_ste_v1.h` and `dr_ste_v2.h`; uses v3 field-layout structs from `mlx5_ifc_dr.h` indirectly through macros.
- Integration role: mixed-version backend. Matching, lookup builders, and most action composition remain v1-derived; only the wire layout of certain action records is updated for v3 hardware.
- Risks: only selected actions were version-specialized, so compatibility depends on unchanged semantics elsewhere; the decap-L3 list logic duplicates v1 logic and must stay aligned except for structure names; `ste_ctx_v3` still uses the v2 modify-field table.
- Study notes: easiest way to read this file is as a delta against v1: all custom functions are thin wrappers around alternate `*_v3` bitfield structs.

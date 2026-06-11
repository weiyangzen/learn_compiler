# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_phy_lcn.c

Source group: `group-002780-2a60f5c2dfd0`
Grouped report: `Docs/researches/groups/group-002780-2a60f5c2dfd0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_phy_lcn.c`
- Purpose: implements LCN-PHY table payloads, typed table accessors, and LCN bring-up helpers for static tables, TX gain programming, RF power table handling, and PAPD compensation cleanup.
- Important symbols: `struct b43_lcntab_tx_gain_tbl_entry` packs per-step TX gain components; `b43_phy_lcn_upload_static_tables()`, `b43_phy_lcn_load_tx_gain_tab()`, `b43_phy_lcn_load_rfpower()`, `b43_phy_lcn_rewrite_rfpower_table()`, `b43_phy_lcn_clean_papd_comp_table()`, and `b43_phy_lcn_tables_init()` form the init sequence.
- Dependencies/integration: uses `B43_PHY_LCN_TABLE_*` registers, SPROM FEM/BT boardflags, current band detection, and board-specific TX gain / software-control tables; table `0x7` offsets `0xc0`, `0x140`, and `0x240` are the main TX-power-related integration points.
- Risks/study notes: support is narrow and board-specific, with explicit error logs for unknown TX gain or SW control tables; `b43_phy_lcn_load_rfpower()` contains a visible `TODO` for computing table `0x240` values, so current behavior only reads source tables and then rewrites existing entries; like the other table helpers, bulk casts assume native layout.

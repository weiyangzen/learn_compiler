# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/initvals_init.h

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/initvals_init.h`
- Purpose: static initialization register tables for MAC, BBP, and DCOC setup.
- Important symbols: `common_mac_reg_table`, `mt76x0_mac_reg_table`, `mt76x0_bbp_init_tab`, `mt76x0_dcoc_tab`.
- Dependencies: shared register macros and `struct mt76_reg_pair`.
- Integration role: these tables are bulk-written during early hardware init to establish baseline MAC/BBP behavior before higher-level calibration.
- Risks: table edits are high-risk because there is little self-documentation and no validation beyond hardware behavior.
- Study notes: useful mainly to know what is table-driven versus computed. The comments around the tables carry more meaning than the values themselves.

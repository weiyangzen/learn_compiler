# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/table.h

Source group: `group-002869-60a6ed40fa8e`
Grouped report: `Docs/researches/groups/group-002869-60a6ed40fa8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/table.h`
- Purpose: table length constants and extern declarations for the RTL8192DU init data arrays.
- Important symbols/config: defines array sizes like `PHY_REG_2T_ARRAYLENGTH`, `RADIOA_2T_ARRAYLENGTH`, `AGCTAB_*_ARRAYLENGTH`, then exposes all arrays from `table.c`.
- Dependencies: included by `phy.c` and `rf.c`.
- Integration role: compile-time contract between the data tables and the replay loops.
- Risks: if lengths drift from `table.c`, consumers will walk malformed data with no local protection.
- Study notes: use this file to quickly identify the table families and their intended cardinality.

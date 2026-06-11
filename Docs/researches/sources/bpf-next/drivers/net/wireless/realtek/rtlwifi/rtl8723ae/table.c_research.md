# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/table.c

Source group: `group-002873-dfb019c00ee7`
Grouped report: `Docs/researches/groups/group-002873-dfb019c00ee7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/table.c`
Purpose: compiled-in hardware initialization tables for MAC, BB PHY, AGC, per-group txpower offsets, and RF path A.

Important symbols/configuration:
- `RTL8723EPHY_REG_1TARRAY`: main BB/PHY register initialization sequence.
- `RTL8723EPHY_REG_ARRAY_PG`: per-power-group/original-offset table used to populate `mcs_txpwrlevel_origoffset`.
- `RTL8723E_RADIOA_1TARRAY`: RF path A script.
- `RTL8723EMAC_ARRAY`: MAC register initialization script.
- `RTL8723EAGCTAB_1TARRAY`: AGC table.

Dependencies:
- Replayed by loaders in `phy.c`/`rf.c`.

Integration role:
- Replaces external firmware/config files for static radio/BB/MAC tuning.
- Acts as ABI-like silicon tuning data tightly coupled to parser logic in `phy.c`.

Risks:
- Opaque magic values with implicit delay sentinels in some arrays.
- Any manual edit is high risk without silicon documentation.
- Pathing is 1T-oriented; code still contains some multi-path branching.

Study notes:
- Treat this as data, not logic. Understanding comes from where each table is consumed.

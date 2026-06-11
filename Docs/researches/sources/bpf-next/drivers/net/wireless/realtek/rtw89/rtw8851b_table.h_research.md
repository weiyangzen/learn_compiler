# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851b_table.h

Source group: `group-002901-a46e95381aea`
Grouped report: `Docs/researches/groups/group-002901-a46e95381aea_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851b_table.h`
- Purpose: declaration-only header exposing 8851B chip-specific table/config objects to the wider `rtw89` driver.
- Important symbols: `rtw89_8851b_phy_bb_table`, `rtw89_8851b_phy_bb_gain_table`, `rtw89_8851b_phy_radioa_table`, `rtw89_8851b_phy_nctl_table`, `rtw89_8851b_trk_cfg`, `rtw89_8851b_dflt_parms`, `rtw89_8851b_rfe_parms_conf[]`.
- Dependencies: includes `core.h` for `struct rtw89_phy_table`, `struct rtw89_txpwr_track_cfg`, `struct rtw89_rfe_parms`, and `struct rtw89_rfe_parms_conf`.
- Integration role: acts as the ABI boundary between chip-agnostic logic and generated/static per-chip register tables; consumers can bind these symbols into `rtw89_chip_info`.
- Risks: no validation or sizing information is present here, so mismatches between declarations and definitions elsewhere would only surface at compile/link time.
- Study notes: useful as an index of which hardware description assets exist for 8851B; actual behavior lives entirely in the corresponding `.c`/table definition units.

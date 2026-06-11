# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_table.h

Source group: `group-002905-a6ff3f0af1b2`
Grouped report: `Docs/researches/groups/group-002905-a6ff3f0af1b2_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_table.h`
- Purpose: declaration-only header for RTL8852B PHY/RF data objects and default config objects defined elsewhere.
- Important symbols: `rtw89_8852b_phy_bb_table`, `rtw89_8852b_phy_bb_gain_table`, `rtw89_8852b_phy_radioa_table`, `rtw89_8852b_phy_radiob_table`, `rtw89_8852b_phy_nctl_table`, `rtw89_8852b_trk_cfg`, `rtw89_8852b_dflt_parms`.
- Dependencies: `core.h` for `struct rtw89_phy_table`, `struct rtw89_txpwr_track_cfg`, and `struct rtw89_rfe_parms`.
- Integration role: forms the ABI surface for 8852B table/config consumers, likely chip-info builders and init/calibration code.
- Risks: pure declaration coupling; any mismatch with definitions is caught only at link/build time. No local ownership or validation exists here.
- Study notes: this file matters mainly as an inventory of 8852B data assets, not logic.

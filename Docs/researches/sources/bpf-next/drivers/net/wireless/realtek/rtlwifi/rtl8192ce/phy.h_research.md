# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/phy.h

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/phy.h`
- Purpose: rtl8192ce-local PHY declarations and constants.
- Important symbols/configuration: redefines many common PHY constants (`IQK_*`, `MAX_TOLERANCE`, `MAX_TXPWR_IDX_NMODE_92S`, `RT_CANNOT_IO(hw)`), plus prototypes for rtl8192ce PHY/RF helpers and table-loading functions.
- Dependencies: same shared driver enums/types as `phy_common.h`.
- Integration role: chip-local header used by `hw.c`, `rf.c`, `sw.c`, `dm.c`.
- Risks: strong duplication with `rtl8192c/phy_common.h` invites drift; several prototype names are misspelled or inconsistent (`rtl92c_phy_config_rf_with_feaderfile`, `_rtl92ce_phy_config_mac_with_headerfile` static-vs-prototype mismatch).
- Study notes: treat it as the chip-local facade, but check the common header when something seems duplicated or inconsistent.

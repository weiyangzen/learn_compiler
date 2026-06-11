# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821a_table.c

Source group: `group-002885-da1070ac1a75`
Grouped report: `Docs/researches/groups/group-002885-da1070ac1a75_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821a_table.c`
- Purpose: static data store for RTL8821A programming tables, TX power limits, power-state scripts, and thermal power-tracking curves.
- Important symbols/configuration: `rtw8821a_mac`, `rtw8821a_agc`, `rtw8821a_bb`, `rtw8821a_bb_pg`, `rtw8821a_rf_a`, and `rtw8821a_txpwr_lmt` are raw register/value datasets wrapped by `RTW_DECL_TABLE_*` macros into `struct rtw_table` exports; `trans_*_8821a` arrays encode power transitions for card disable/enable/LPS flows; `card_enable_flow_8821a[]`, `enter_lps_flow_8821a[]`, and `card_disable_flow_8821a[]` compose those scripts; `rtw8821a_rtw_pwr_track_tbl` binds multiple 2G/5G positive/negative swing lookup arrays into one thermal-compensation table.
- Dependencies: depends on parser/loader logic hidden behind `RTW_DECL_TABLE_*`, shared power-sequence enums/masks, and core PHY code that interprets BB PG, TX power limit, and power-tracking layouts.
- Integration role: data backend for `rtw8821a_hw_spec`; almost every initialization/calibration path in `rtw8821a.c` reaches into these exported tables.
- Risks: the encoded control words in the AGC/RF tables (`0x8000...`, `0x9000...`, `0xA0000000`, `0xB0000000`) are opaque here and only safe if the loader semantics are understood; editing raw values is high-risk. Power sequences are interface-masked, so subtle USB/PCI/SDIO differences live in data rather than code.
- Study notes: treat this as firmware-like declarative input. For understanding behavior, focus on the macro families and on how `rtw_chip_info` selects these tables, not on memorizing individual constants.

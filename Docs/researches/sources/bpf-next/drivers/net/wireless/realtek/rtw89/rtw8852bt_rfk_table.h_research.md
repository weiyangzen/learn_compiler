# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk_table.h

Source group: `group-002905-a6ff3f0af1b2`
Grouped report: `Docs/researches/groups/group-002905-a6ff3f0af1b2_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk_table.h`
- Purpose: extern declarations for the RFK/TSSI table objects defined in `rtw8852bt_rfk_table.c`.
- Important symbols: one `extern const struct rtw89_rfk_tbl ..._tbl` per system/init/slope/alignment table.
- Dependencies: `phy.h` for `struct rtw89_rfk_tbl`.
- Integration role: narrow ABI between the parser-driven RFK data file and the RFK logic file.
- Risks: declaration/definition skew would be a link-time failure; otherwise this file is low-risk.
- Study notes: useful as an index of available parser tables and their naming scheme.

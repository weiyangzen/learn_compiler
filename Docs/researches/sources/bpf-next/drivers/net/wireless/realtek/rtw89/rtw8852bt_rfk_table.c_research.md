# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk_table.c

Source group: `group-002905-a6ff3f0af1b2`
Grouped report: `Docs/researches/groups/group-002905-a6ff3f0af1b2_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk_table.c`
- Purpose: declarative register programming tables for 8852BT RFK/TSSI setup, emitted as `rtw89_rfk_tbl` objects via macros.
- Important symbols/configuration: arrays like `rtw8852bt_tssi_sys_defs`, per-path/per-band system tables, init-TXPWR tables, HE-TB tables, DCK tables, DAC-gain tables, slope tables, alignment tables, and final slope-enable tables. `RTW89_DECLARE_RFK_TBL(...)` turns each array into a parser-consumable table object.
- Dependencies: `rtw8852bt_rfk_table.h` and whatever `RTW89_DECL_RFK_WM` / `RTW89_DECLARE_RFK_TBL` expand to.
- Integration role: consumed by `rtw89_rfk_parser()` and `rtw89_rfk_parser_by_cond()` calls in `rtw8852bt_rfk.c`, letting the logic layer select predefined register scripts instead of open-coding every write.
- Risks: the file is dense with literal addresses, masks, and values, so review/debug is data-centric rather than semantic. A single bad constant silently changes hardware behavior. The visible subset is TSSI-focused; no comments explain derivation.
- Study notes: correlate table names directly with callers in `rtw8852bt_rfk.c`; the naming is systematic enough to trace path/band use without reading every row.

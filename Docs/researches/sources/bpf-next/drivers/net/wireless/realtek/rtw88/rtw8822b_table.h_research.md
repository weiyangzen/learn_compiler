# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822b_table.h

Source group: `group-002887-bb2c40123ba0`
Grouped report: `Docs/researches/groups/group-002887-bb2c40123ba0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822b_table.h`
- Purpose: thin declaration header for RTL8822B hardware configuration tables. It exposes the table symbols but contains no data or logic.
- Important symbols: `rtw8822b_mac_tbl`, `agc_tbl`, `bb_tbl`, per-board-page tables (`bb_pg_type2/3/5_tbl`), per-path RF tables (`rf_a_tbl`, `rf_b_tbl`), and per-type transmit-power-limit tables (`txpwr_lmt_type0/2/5_tbl`).
- Dependencies: relies on `struct rtw_table` being defined elsewhere in the rtw88 core.
- Integration role: lets chip-specific code and bus frontends refer to shared 8822B init/calibration tables without embedding them here.
- Risks and study notes: the contract is purely symbol naming/type matching. Any mismatch between these `extern` declarations and the actual table definitions will fail at link time. The table naming also hints that RFE/board variants are selected by “type” rather than separate code paths.

# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723d_table.h

Source group: `group-002883-0042ab772b99`
Grouped report: `Docs/researches/groups/group-002883-0042ab772b99_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723d_table.h`
Purpose: declaration header for RTL8723D table objects.

Important symbols/configuration:
- Declares `rtw8723d_mac_tbl`, `rtw8723d_agc_tbl`, `rtw8723d_bb_tbl`, `rtw8723d_bb_pg_tbl`, `rtw8723d_rf_a_tbl`, and `rtw8723d_txpwr_lmt_tbl`.

Dependencies:
- Used by `rtw8723d.c`.

Integration role:
- Lightweight interface between static table definitions and the chip descriptor.

Risks:
- Synchronization-only risk.

Study notes:
- No logic here.

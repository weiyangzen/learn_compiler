# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821a_table.h

Source group: `group-002885-da1070ac1a75`
Grouped report: `Docs/researches/groups/group-002885-da1070ac1a75_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821a_table.h`
- Purpose: declaration header for RTL8821A table exports and power flows.
- Important symbols: externs for `rtw8821a_*_tbl`, `card_enable_flow_8821a[]`, `enter_lps_flow_8821a[]`, `card_disable_flow_8821a[]`, and `rtw8821a_rtw_pwr_track_tbl`.
- Dependencies: same pattern as the 8814A table header; assumes core struct types are already visible.
- Integration role: links `rtw8821a.c` to the data-only assets in `rtw8821a_table.c`.
- Risks: no logic, but the header surface defines what the chip implementation can legally consume.
- Study notes: compare against `rtw8814a_table.h`; 8821A exposes fewer RF paths and only one visible RF radio table.

# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814a_table.h

Source group: `group-002885-da1070ac1a75`
Grouped report: `Docs/researches/groups/group-002885-da1070ac1a75_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814a_table.h`
- Purpose: declaration hub for RTL8814A table assets and power-sequence entry points; this header exposes register/programming blobs without defining behavior.
- Important symbols: `rtw8814a_*_tbl` covers MAC/AGC/BB/BB-PG/RF/TX power limit tables, plus per-`typeN` variants for BB PG, TX power limits, and power tracking; `card_disable_flow_8814a[]` and `card_enable_flow_8814a[]` expose power-state scripts.
- Dependencies: requires struct definitions from surrounding `rtw88` core (`struct rtw_table`, `struct rtw_pwr_track_tbl`, `struct rtw_pwr_seq_cmd`), but includes no headers itself.
- Integration role: consumed by the 8814A chip description and bus front-ends so generic `rtw88` code can load chip-specific initialization/calibration data.
- Risks: many type-specific externs imply strong coupling to efuse/RFE selection logic elsewhere; missing or mismatched definitions would fail link-time or silently select wrong calibration paths.
- Study notes: this file is a manifest, not logic; the key follow-up is where `*_typeN_tbl` is selected and how `struct rtw_table` interprets the encoded arrays.

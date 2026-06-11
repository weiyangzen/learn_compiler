# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8812a_table.h

Source group: `group-002884-5ca8e64d078a`
Grouped report: `Docs/researches/groups/group-002884-5ca8e64d078a_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8812a_table.h`

- Purpose: extern declarations for all RTL8812A tables, power flows, and power-tracking structures.
- Important symbols: table exports (`rtw8812a_mac_tbl`, `rtw8812a_agc_tbl`, `rtw8812a_bb_tbl`, RF tables, TX power-limit table), power-flow arrays (`card_enable_flow_8812a`, `enter_lps_flow_8812a`, `card_disable_flow_8812a`), and the two `rtw_pwr_track_tbl` variants.
- Dependencies: consumers need the underlying `struct rtw_table`, `struct rtw_pwr_seq_cmd`, and `struct rtw_pwr_track_tbl` types from core headers.
- Integration role: separates the very large data file from procedural code in `rtw8812a.c`.
- Risks: name mismatches between declarations and macro-generated definitions would surface only at link time.
- Study notes: use this as an index into `rtw8812a_table.c`.

# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8812a_table.c

Source group: `group-002884-5ca8e64d078a`
Grouped report: `Docs/researches/groups/group-002884-5ca8e64d078a_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8812a_table.c`

- Purpose: declarative hardware data for RTL8812A: MAC/AGC/BB/RF init sequences, per-board BB power-gain pages, TX power limits, power-state transitions, and thermal power-tracking curves.
- Important symbols: `RTW_DECL_TABLE_PHY_COND(...)` and `RTW_DECL_TABLE_RF_RADIO(...)` expose loader-friendly tables such as `rtw8812a_mac_tbl`, `rtw8812a_agc_tbl`, `rtw8812a_bb_tbl`, `rtw8812a_rf_a_tbl`, `rtw8812a_rf_b_tbl`; `RTW_DECL_TABLE_BB_PG(...)` exports BB per-gain pages; `RTW_DECL_TABLE_TXPWR_LMT(...)` exports the large regulatory/power-limit matrix; `card_enable_flow_8812a`, `enter_lps_flow_8812a`, and `card_disable_flow_8812a` package power-sequence command arrays; `rtw8812a_rtw_pwr_track_tbl` and `_rfe3_tbl` provide thermal compensation curves.
- Dependencies: parsed by generic table/power-sequence loaders defined elsewhere; includes `main.h`, `phy.h`, and the matching header for extern declarations.
- Integration role: these constants are referenced directly from `rtw8812a_hw_spec` and from power-on/off paths, so they form most of the chip’s static hardware programming contract.
- Risks: the data is opaque and mostly unvalidated in this file; special marker words are mixed into raw register/value streams, and their exact semantics live in external table loaders; duplication between normal and `rfe3` tables increases drift risk.
- Study notes: read by category, not linearly. The most important split is init tables vs power limits vs sleep/power sequences vs thermal tracking tables.

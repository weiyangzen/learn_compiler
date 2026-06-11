# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8703b_tables.c

Source group: `group-002883-0042ab772b99`
Grouped report: `Docs/researches/groups/group-002883-0042ab772b99_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8703b_tables.c`
Purpose: static initialization/configuration tables for RTL8703B MAC, AGC, BB, RF, BB power-group, and txpower limits.

Important symbols/configuration:
- `rtw8703b_bb_pg[]`: per-path/baseband power-group settings.
- `rtw8703b_txpwr_lmt[]`: tx power limits parameterized by regulatory domain, band, bandwidth, and rate section.
- `rtw8703b_mac[]`, `rtw8703b_agc[]`, `rtw8703b_bb[]`, `rtw8703b_rf_a[]`: raw register/value sequences.
- `RTW_DECL_TABLE_*` macros wrap arrays into `struct rtw_table` objects exported to the core.

Dependencies:
- `main.h`, `phy.h`, and declaration macros/types from the core table-loading infrastructure.
- Referenced by `rtw8703b_hw_spec`.

Integration role:
- `rtw_phy_load_tables()` and related common helpers consume these tables during chip initialization.
- `txpwr_lmt_tbl` feeds power-limit logic keyed by regulatory selection.

Risks:
- Pure data, but correctness is entirely table-driven; a single wrong literal can misconfigure RF/BB state.
- The tables are opaque without vendor documentation; maintainability is low.

Study notes:
- The comments above `rtw8703b_txpwr_lmt[]` explain the compact encoding; that is the main semantic clue for the txpower table.
- The MAC/AGC/BB/RF arrays are better treated as firmware-like blobs applied by common loaders.

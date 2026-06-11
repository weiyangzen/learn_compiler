# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723d_table.c

Source group: `group-002883-0042ab772b99`
Grouped report: `Docs/researches/groups/group-002883-0042ab772b99_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723d_table.c`
Purpose: static RTL8723D configuration tables for MAC, AGC, BB, BB power groups, RF A, and txpower limits.

Important symbols/configuration:
- `rtw8723d_mac[]`, `rtw8723d_agc[]`, `rtw8723d_bb[]`, `rtw8723d_rf_a[]`: hardware init scripts as raw register/value arrays.
- `rtw8723d_bb_pg[]`: BB power-group config pairs.
- `rtw8723d_txpwr_lmt[]`: txpower limits keyed by regd/band/bw/rate section/channel-like index.
- `RTW_DECL_TABLE_*` macros export the arrays as `struct rtw_table`.

Dependencies:
- Core table-loading macros/types from `main.h`/`phy.h`.
- Consumed by `rtw8723d_hw_spec`.

Integration role:
- Loaded by common init code to bring the chip to a vendor-tuned baseline.
- Provides txpower policy data used after regulatory selection.

Risks:
- Opaque literal tables are difficult to review; data-entry mistakes are high impact.
- The RF table includes embedded condition-like control words, so parsing is more complex than plain pairs.

Study notes:
- Treat these tables as structured firmware parameters.
- Compare with `rtw8703b_tables.c` to see family similarities and chip deltas.

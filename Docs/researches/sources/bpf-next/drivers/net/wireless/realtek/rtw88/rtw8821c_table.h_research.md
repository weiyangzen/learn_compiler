# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821c_table.h

Source group: `group-002886-6967b9853116`
Grouped report: `Docs/researches/groups/group-002886-6967b9853116_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821c_table.h`
Purpose: public declarations for the RTW8821C table exports.

Important symbols/configuration:
- Declares seven `extern const struct rtw_table` objects:
  - `rtw8821c_mac_tbl`
  - `rtw8821c_agc_tbl`
  - `rtw8821c_agc_btg_type2_tbl`
  - `rtw8821c_bb_tbl`
  - `rtw8821c_bb_pg_type0_tbl`
  - `rtw8821c_rf_a_tbl`
  - `rtw8821c_txpwr_lmt_type0_tbl`

Dependencies:
- Depends on `struct rtw_table` being defined before inclusion by callers.
- Backed by definitions in `rtw8821c_table.c`.

Integration role:
- Separates large generated-like table data from chip/transport driver code.
- Lets `rtw8821c` hardware-spec code wire these tables into `struct rtw_chip_info`.

Risks:
- Thin header, but any mismatch between declared names here and macro-generated definitions in the `.c` file would break linkage.
- No type distinction beyond `struct rtw_table`, so wrong-table wiring is possible elsewhere.

Study notes:
- Useful as the inventory of RTW8821C table assets; the actual semantics live in the `.c` file and the table consumers.

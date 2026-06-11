## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`

Purpose: this chunk defines the default RFE parameter bundle for the Realtek RTW8852C device/table implementation.

Important symbol:

- `rtw89_8852c_dflt_parms`: exported/visible `const struct rtw89_rfe_parms` instance.
- It wires together per-band transmit power limit tables:
  - 2.4 GHz: `rtw89_8852c_txpwr_lmt_2g`, `rtw89_8852c_txpwr_lmt_ru_2g`
  - 5 GHz: `rtw89_8852c_txpwr_lmt_5g`, `rtw89_8852c_txpwr_lmt_ru_5g`
  - 6 GHz: `rtw89_8852c_txpwr_lmt_6g`, `rtw89_8852c_txpwr_lmt_ru_6g`
- It also references:
  - `rtw89_8852c_byr_table`
  - `rtw89_8852c_tx_shape_lmt`
  - `rtw89_8852c_tx_shape_lmt_ru`

Dependencies: this initializer depends on the definition of `struct rtw89_rfe_parms` and on the referenced table objects being defined elsewhere in the same file or compilation unit. The field layout requires nested members named `rule_2ghz`, `rule_5ghz`, `rule_6ghz`, and `tx_shape`, each with `.lmt` and `.lmt_ru` where applicable.

Integration role: this is a central aggregation point that binds RTW8852C regulatory/RFE transmit-power and shaping data into one default parameter object. Other driver code can consume this single struct instead of directly selecting individual per-band tables.

Risks: because all fields are raw pointers to static tables, a wrong table reference would silently apply incorrect limits or shaping behavior for an entire band. Missing or mismatched table definitions would fail at compile/link time. Structural changes to `struct rtw89_rfe_parms` could also break this designated initializer.

Study notes: this chunk is mostly declarative data wiring. The behavior is not in this snippet; the key thing to trace next would be where `rtw89_8852c_dflt_parms` is consumed and how `.lmt`, `.lmt_ru`, and `.byr_tbl` are interpreted by the rtw89 regulatory or transmit-power setup paths.

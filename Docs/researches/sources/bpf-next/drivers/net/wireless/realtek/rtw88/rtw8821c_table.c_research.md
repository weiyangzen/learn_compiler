# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821c_table.c

Source group: `group-002886-6967b9853116`
Grouped report: `Docs/researches/groups/group-002886-6967b9853116_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821c_table.c`
Purpose: this is the RTW8821C data table bundle, not algorithmic logic. It packages MAC, AGC, baseband, RF, per-path baseband paging, and transmit-power-limit programming data into exported `struct rtw_table` objects.

Important symbols/configuration:
- Raw register/value tables: `rtw8821c_mac`, `rtw8821c_agc`, `rtw8821c_agc_btg_type2`, `rtw8821c_bb`, `rtw8821c_rf_a`.
- Structured tables: `rtw8821c_bb_pg_type0` (`struct rtw_phy_pg_cfg_pair`) and `rtw8821c_txpwr_lmt_type0` (`struct rtw_txpwr_lmt_cfg_pair`).
- Export macros: `RTW_DECL_TABLE_PHY_COND(...)`, `RTW_DECL_TABLE_BB_PG(...)`, `RTW_DECL_TABLE_RF_RADIO(...)`, `RTW_DECL_TABLE_TXPWR_LMT(...)` generate the public `*_tbl` objects declared in the header.
- The AGC/BB/RF arrays include sentinel/control words like `0x80001004`, `0x90001005`, `0xA0000000`, `0xB0000000`; these are table-language opcodes interpreted by the PHY loader, not plain register addresses.

Dependencies:
- Includes `main.h`, `phy.h`, `rtw8821c_table.h`.
- Consumed by the rtw88 PHY/table-loading framework via `rtw_phy_cfg_mac/agc/bb/...` parsers and the generated `rtw_table` exports.

Integration role:
- Acts as chip bring-up firmware-in-C: the driver can initialize 8821C MAC/PHY/RF blocks and apply regulatory/power limits without embedding those values in procedural code.
- The `*_btg_type2` variant suggests board/RFE-specific AGC programming, likely selected by runtime board configuration elsewhere.

Risks:
- Extremely opaque magic-number data; correctness depends on ordering and parser semantics.
- Large duplicated regions increase drift risk during edits.
- Regulatory tables (`txpwr_lmt`) are safety-critical: small changes can alter legal tx power behavior.
- These tables are effectively ABI-like between table producers and loader macros/parsers.

Study notes:
- To understand the control tokens, inspect the `RTW_DECL_TABLE_*` macros and the corresponding `rtw_phy_cfg_*` loaders in the PHY code.
- Compare with other chip table files to separate generic table encoding from 8821C-specific values.

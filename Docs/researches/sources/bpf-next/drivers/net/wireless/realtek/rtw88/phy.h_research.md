# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/phy.h

Source group: `group-002882-d97f52f08d16`
Grouped report: `Docs/researches/groups/group-002882-d97f52f08d16_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/phy.h`
- Purpose: PHY public header declaring exported PHY helpers, table declaration macros, tx-power configuration record types, and a few inline RFE selection helpers.
- Important symbols:
  - API surface includes runtime control (`rtw_phy_init`, `rtw_phy_dynamic_mechanism`, DIG helpers, CFO parsing), RF accessors, table parsers/loaders, and TX power APIs.
  - `struct rtw_txpwr_lmt_cfg_pair` and `struct rtw_phy_pg_cfg_pair` define the on-disk/in-code schema for power-limit and per-rate power tables.
  - Table declaration macros (`RTW_DECL_TABLE_PHY_COND`, `RTW_DECL_TABLE_RF_RADIO`, `RTW_DECL_TABLE_BB_PG`, `RTW_DECL_TABLE_TXPWR_LMT`) package static arrays into `struct rtw_table`.
  - `rtw_get_rfe_def()` and `rtw_check_supported_rfe()` are the main helpers for resolving board-specific PHY tables from efuse `rfe_option`.
- Dependencies/integration: extends `main.h` abstractions with PHY-specific declarations; used by chip-specific table definition files and by core code calling PHY services.
- Risks:
  - The macros encode parse callback selection; mixing table data with the wrong macro would misinterpret entries at runtime.
  - `rtw_get_rfe_def()` trusts `efuse->rfe_option` bounds against `rfe_defs_size`; unsupported values fall back to `NULL` and later hard errors.
- Study notes: this header is mostly an interface layer. The inline RFE helpers explain how board-dependent PHY tables are selected before `phy.c` loads them.

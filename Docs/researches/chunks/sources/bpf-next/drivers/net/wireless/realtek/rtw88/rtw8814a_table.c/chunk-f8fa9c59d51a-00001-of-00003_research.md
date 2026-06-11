## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c`

This chunk is a Realtek `rtw88` RTL8814A hardware-configuration table source. It is almost entirely static data: register/value programming sequences for MAC, AGC, baseband, per-rate/baseband power-group tables, and RF radio paths. The file includes `main.h`, `phy.h`, and `rtw8814a_table.h`, so the actual table interpretation and exported table objects come from driver-local PHY/table macros, not from logic visible here.

Important visible symbols:

- `rtw8814a_mac`: MAC register/value pairs, declared through `RTW_DECL_TABLE_PHY_COND(rtw8814a_mac, rtw_phy_cfg_mac)`.
- `rtw8814a_agc`: AGC programming table, dominated by repeated writes to `0x81C` under many condition-marker blocks such as `0x80000001`, `0x90000002`, `0xA0000000`, `0xB0000000`; declared as `rtw_phy_cfg_agc`.
- `rtw8814a_bb`: large baseband initialization table, including common BB registers, mirrored per-RF/path register regions around `0xCxx`, `0xExx`, `0x18xx`, and `0x1Axx`, plus long indirect/table-write style sequences to repeated addresses like `0xC60`, `0xE60`, `0x1860`, `0x1A60`, `0x1998`, and `0x1B80`; declared as `rtw_phy_cfg_bb`.
- `rtw8814a_bb_pg` and variants `rtw8814a_bb_pg_type0`, `type2`, `type3`, `type4`, `type5`, `type7`, `type8`: arrays of `struct rtw_phy_pg_cfg_pair`, each row shaped like `{ band?, path?, rate/group?, reg, mask, value }` from visible field usage. The variants adjust mostly power/value nibbles for the same register sets.
- `rtw8814a_rf_a`: RF radio table for path `A`, declared with `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_a, A)`.
- `rtw8814a_rf_b`: RF radio table for path `B`; this chunk cuts off mid-array, so its declaration and tail are not visible.

The dependency/integration pattern is macro-driven: static `const` arrays are wrapped by `RTW_DECL_TABLE_*` macros, likely producing table descriptors consumed by the RTL8814A PHY setup path. There is no runtime branching code in this chunk; condition-like entries are encoded into the data stream and must be understood by the table parser in included driver code.

Risks and maintenance notes:

- The table format is fragile: a missing pair, reordered conditional marker, or wrong mask/value can silently misprogram hardware.
- The repeated conditional-marker sequences make manual review difficult; changes should be compared against vendor/reference tables or known-good dumps.
- `rtw8814a_bb_pg*` variants are highly duplicated with small value differences, so copy/paste drift is a real risk.
- This chunk is partial: RF path B is truncated, and any later RF paths or final declarations are unavailable here.

Study notes: treat this file as hardware ABI/configuration data, not algorithmic C. The most useful way to study it is to first learn the `RTW_DECL_TABLE_PHY_COND`, `RTW_DECL_TABLE_BB_PG`, `RTW_DECL_TABLE_RF_RADIO`, and `rtw_phy_pg_cfg_pair` definitions, then map the repeated register regions to RTL8814A MAC/BB/RF paths.

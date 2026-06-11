# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/hw_common.c

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/hw_common.c`
Purpose: shared hardware-control helpers spanning beacon control, generic get/set HW vars, LLT programming, security enablement, EEPROM/efuse parsing, rate-table/rate-mask programming, GPIO radio switch handling, and CAM key installation.

Important symbols/configuration: `rtl92d_get_hw_reg()` / `rtl92d_set_hw_reg()` are the central variable switchboards. EEPROM parsing lives in `_rtl92d_readpowervalue_fromprom()`, `_rtl92d_read_txpower_info()`, `_rtl92d_read_adapter_info()`, and `rtl92d_read_eeprom_info()`. Rate adaptation splits between direct ARFR programming (`rtl92d_update_hal_rate_table`) and firmware H2C mask updates (`rtl92d_update_hal_rate_mask`).

Dependencies/integration: depends on CAM helpers, efuse access, PHY helpers from `phy_common.c`, firmware H2C helpers, and common register constants. The PCI variant overrides some HW vars in `rtl8192de/hw.c` but falls back here for most behavior.

Risks/study notes: efuse parsing is dense and offset-heavy; channel/group indexing is easy to get wrong. `_rtl92d_read_macphymode_from_prom()` and chip-cut detection materially change later PHY/band assumptions. `rtl92d_set_key()` mixes AP/station/group/pairwise paths and is a good place to trace security CAM behavior.

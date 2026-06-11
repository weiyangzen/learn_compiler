# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/regd.c

Source group: `group-002899-48ae717675c0`
Grouped report: `Docs/researches/groups/group-002899-48ae717675c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/regd.c`
- Purpose: regulatory-domain policy engine for `rtw89`; maps ISO alpha2 country codes to per-band tx-power regimes, installs the `wiphy` regulatory notifier, applies ACPI-driven country exceptions, and recalculates 6 GHz power/TPE constraints.
- Important symbols/configuration: `COUNTRY_REGD()` builds `struct rtw89_regd` entries; `rtw89_regd_map[]` is the large built-in country table; `rtw89_ww_regd` is the worldwide fallback; `rtw89_alpha2_list_eu` expands `EU` ACPI policy entries into specific countries.
- Core flow: `rtw89_regd_setup()` chooses firmware-supplied vs built-in regd data, sets defaults, runs `rtw89_regd_setup_unii4()` and `rtw89_regd_setup_6ghz()`, then assigns `wiphy->reg_notifier`; `rtw89_regd_init_hint()` seeds the kernel regulatory core from efuse if the chip has a non-worldwide country code.
- Policy application: UNII-4, 6 GHz availability, 6 GHz SP, 6 GHz VLP, TAS, and antenna-gain gating are all encoded as per-country bitmaps in `rtwdev->regulatory`; `rtw89_regd_notifier()` updates the active regd, applies those policy bitmaps, and finally calls `rtw89_core_set_chip_txpwr()`.
- 6 GHz specifics: `rtw89_reg_6ghz_power_recalc()` derives the effective power mode from active links and blocks SP/VLP by policy; `rtw89_reg_6ghz_tpe_recalc()` intersects AP-advertised TPE limits across all active 6 GHz links and stores the minimum allowed constraint.
- Dependencies: Linux cfg80211/mac80211 (`wiphy`, `regulatory_request`, parsed TPE structs), ACPI DSM helpers (`rtw89_acpi_evaluate_dsm()` and related structs/bitfields), firmware regulatory element data (`elm_info->regd`), and power-save/core tx-power hooks.
- Risks: country lookup is linear and silently falls back to worldwide on miss; 6 GHz band removal frees `wiphy->bands[NL80211_BAND_6GHZ]` storage in-place, so setup ordering/lifetime matters; policy semantics are easy to invert because some bitmaps mean “blocked unless cleared”; per-country bitmaps depend on `RTW89_REGD_MAX_COUNTRY_NUM` matching the map size.
- Study notes: read this alongside the definitions of `struct rtw89_regd`, `struct rtw89_regulatory_info`, ACPI DSM enums/bitfields, and `rtw89_core_set_chip_txpwr()` to see how regulatory selections become actual tx-power tables.

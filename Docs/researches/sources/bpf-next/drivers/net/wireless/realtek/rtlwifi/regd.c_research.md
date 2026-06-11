# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/regd.c

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/regd.c`
- Purpose: rtlwifi regulatory-domain setup and notifier handling.
- Important symbols/configuration: static country-code map `all_countries`; custom regdomain definitions (`rtl_regdom_*`); helpers applying beaconing, active-scan, and radar flags; channel-plan translation `channel_plan_to_country_code()`; init entry `rtl_regd_init()`; notifier `rtl_reg_notifier()`.
- Dependencies: cfg80211 regulatory API, wiphy bands/channels, efuse-derived `channel_plan`, and `rtl_regulatory` state in `rtl_priv`.
- Integration role: converts EEPROM channel plan into an initial custom world/regional regulatory domain, then adjusts channel flags as cfg80211 country information arrives.
- Risks: custom rules are coarse and static; active-scan and IBSS flags are reopened conditionally, so behavior depends on notifier initiator and existing beacon/country-IE state.
- Study notes: read `rtl_regd_init()` first, then `_rtl_reg_notifier_apply()` to see what changes later versus at driver init.

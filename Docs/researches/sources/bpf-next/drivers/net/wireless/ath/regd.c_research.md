# Research: sources/bpf-next/drivers/net/wireless/ath/regd.c

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/regd.c`
- Purpose: Shared regulatory-domain logic for ATH devices. Validates EEPROM regdomain/country data, builds/customizes cfg80211 regulatory rules, applies DFS/NO_IR exceptions, and handles dynamic country updates.
- Important symbols: world regdomain tables (`ath_world_regdom_*`), `ath_is_world_regd()`, `ath_reg_notifier_apply()`, `ath_regd_init()`, `ath_regd_get_band_ctl()`, `__ath_regd_init()`.
- Dependencies/config: cfg80211/mac80211 regulatory APIs, data tables from `regd_common.h`, public types/macros from `regd.h`.
- Integration role: Common policy layer between ATH EEPROM regulatory metadata and cfg80211 `wiphy` state.
- Risks: Behavior is highly conditional on initiator (`CORE`, `DRIVER`, `USER`, `COUNTRY_IE`) and build flags like `CONFIG_ATH_REG_DYNAMIC_USER_REG_HINTS`. World-regdomain handling restores a saved copy on core updates. Some policy is intentionally permissive only for specific SKUs/countries.
- Study notes: Radar enforcement is always re-applied on 5 GHz DFS ranges. India has a narrower radar range than other domains in `ath_is_radar_freq()`.

# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/core.h

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/core.h`
- Purpose: public header for the shared core layer.
- Important symbols/configuration: `RTL_SUPPORTED_FILTERS`; DIG thresholds (`DM_DIG_*`, `DM_FALSEALARM_*`); enums for CCK packet-detection stages and DIG connect/ext-port state; declarations for exported helpers and `rtl_ops`.
- Dependencies: relies on `struct ieee80211_ops`, `struct ieee80211_hw`, firmware callback types, and workqueue types from included kernel headers via transitive includes.
- Integration role: small ABI surface between generic rtlwifi code and chip/bus modules.
- Risks: threshold macros are global defaults, so chip-specific code may silently depend on them without local documentation.
- Study notes: read alongside `rtl_dm_diginit()` in `core.c` and any chipset DM code that consumes these constants.

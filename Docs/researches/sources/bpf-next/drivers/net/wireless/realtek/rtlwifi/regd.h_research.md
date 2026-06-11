# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/regd.h

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/regd.h`
- Purpose: regulatory header with country-code enums and init/notifier declarations.
- Important symbols/configuration: compatibility aliases redefining `IEEE80211_CHAN_NO_IBSS` and `IEEE80211_CHAN_PASSIVE_SCAN` to `IEEE80211_CHAN_NO_IR`; `struct country_code_to_enum_rd`; `enum country_code_type_t`.
- Dependencies: cfg80211/mac80211 channel flag definitions.
- Integration role: shared contract between the regulatory implementation and the rest of rtlwifi.
- Risks: the compatibility macro remapping hides semantic differences across kernel versions.
- Study notes: useful mainly for interpreting `regd.c` tables and country-code values.

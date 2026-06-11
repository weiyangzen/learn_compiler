# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/reg.c

Source group: `group-002741-0b2189fef0fb`
Grouped report: `Docs/researches/groups/group-002741-0b2189fef0fb_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/reg.c`
- Purpose: handles regulatory-domain processing and synchronization between firmware, mac80211/cfg80211, and per-radio channel lists, including user country changes, regdomain construction from firmware rules, and deferred channel-list updates.
- Important symbols/config: default world regdomain, `ath12k_reg_notifier()`, `ath12k_reg_update_chan_list()`, `ath12k_regd_update()`, `ath12k_reg_build_regd()`, ETSI weather-radar band splitting, rule/flag mapping helpers, validation/reset helpers, and the two workqueue handlers for regdomain application and channel-list pushes.
- Dependencies/integration/risk notes: depends on `cfg80211` regulatory core, WMI regulatory/channel commands, mac state (`scan`, `11d`), and ath12k frequency-range tracking. Risks are subtle: per-radio vs shared-wiphy synchronization, choosing 6 GHz pdev rules preferentially, blocking on scan/11d completions before sending channel lists, fallback behavior on firmware/host mismatch, and correct translation of firmware flags to nl80211 rules, especially DFS/PSD/320 MHz behavior.

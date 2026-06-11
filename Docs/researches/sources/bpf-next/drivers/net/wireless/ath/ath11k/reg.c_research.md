# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/reg.c

Source group: `group-002735-2d5f2504f567`
Grouped report: `Docs/researches/groups/group-002735-2d5f2504f567_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/reg.c`
- Purpose: regulatory-domain management for ath11k: receives firmware regulatory channel lists, builds cfg80211 regdomains, handles user country changes, updates firmware scan channel lists, and manages 6 GHz / ETSI weather-radar specifics.
- Important symbols/config: fallback `ath11k_world_regd`; `ath11k_reg_notifier()` for self-managed wiphy requests; `ath11k_reg_build_regd()` constructs rules from firmware `cur_regulatory_info`; `ath11k_regd_intersect()` enforces intersection with default regd on user changes; weather radar CAC handling around `5590-5650 MHz`.
- Dependencies: cfg80211/regulatory core, WMI country/channel-list commands, ath11k MAC 11d scan state, workqueues, and per-radio stored regdomain state in `ath11k_base`.
- Integration role: keeps driver, firmware, and userspace regulatory state aligned. `ath11k_reg_handle_chan_list()` stores default/new regdomains, triggers `regd_update_work`, and `ath11k_reg_update_chan_list()` sends active channel lists back to firmware.
- Risks/study notes: explicit comment says same-phy multi-interface concurrency is not yet represented in regdomain selection; first vif type is used as a proxy. Fallback/revert behavior on regd-update failure is still TODO, so error paths can leave host and firmware temporarily divergent.

# Research: sources/bpf-next/net/wireless/chan.c

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/wireless/chan.c`
- Purpose: central channel-definition, DFS, regulatory, and usability logic for cfg80211.
- Important symbols: validation path `cfg80211_chandef_valid()`, width conversion `nl80211_chan_width_to_mhz()`, compatibility checks `cfg80211_chandef_compatible()`, usability checks `_cfg80211_chandef_usable()/cfg80211_chandef_usable()`, DFS helpers (`cfg80211_chandef_dfs_required`, `cfg80211_chandef_dfs_usable`, `cfg80211_chandef_dfs_cac_time`), regulatory-beacon checks, and helpers for AP/mesh/monitor code like `wdev_chandef()`.
- Important configuration/data: `for_each_subchan` and `for_each_s1g_subchan` macros drive most wide-channel scans; puncturing validity tables for 80/160/320 MHz are embedded here; 6 GHz center-frequency validation is explicit.
- Dependencies: broad use of `wiphy`, `wireless_dev`, channel flags/capabilities, regulatory helpers, and driver-advertised PHY capabilities (`ht_cap`, `vht_cap`, `eht_cap`, `edmg_cap`).
- Integration role: this file is the policy engine used before almost every channel-sensitive operation in cfg80211, including AP/mesh bring-up, DFS CAC, background radar, and regulatory “can beacon” decisions.
- Risks: many correctness-critical branches depend on width/band-specific rules; puncturing, S1G, EDMG, 6 GHz, 80+80, and 320 MHz all have bespoke validation. Silent capability mismatches can surface as `false` usability rather than clear errors.
- Study notes: follow the layering: structural validity first, then capability usability, then regulatory/DFS constraints. The permissive IR/DFS helpers are the regulatory exception paths.

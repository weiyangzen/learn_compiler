# Research: sources/bpf-next/net/mac80211/cfg.c

Source group: `group-004088-2efe4388cd35`
Grouped report: `Docs/researches/groups/group-004088-2efe4388cd35_research.md`

## `sources/bpf-next/net/mac80211/cfg.c`
- Purpose: visible portion is the main cfg80211 glue for mac80211, implementing interface management, key/station/AP/NAN/mesh configuration, channel/radar/CSA/color-change flows, power/rate settings, and finally wiring `mac80211_config_ops`.
- Important symbols: `mac80211_config_ops`; key helpers (`ieee80211_add_key`, `ieee80211_get_key`), AP lifecycle (`ieee80211_start_ap`, `ieee80211_change_beacon`, `ieee80211_stop_ap`), station lifecycle (`ieee80211_add_station`, `ieee80211_change_station`), channel switch/color change finalizers, scan/ROC hooks, TX power, bitrate mask, NAN helpers, and many `drv_*` callouts.
- Dependencies: broad internal surface: `ieee80211_i.h`, `driver-ops.h`, rate/mesh/WME helpers, RCU, cfg80211 data structures, link-aware MLO objects, timers/workqueues, and numerous capability flags from both wiphy and hardware.
- Integration role: this is the policy/translation layer between cfg80211 userspace operations and mac80211/driver state machines. It validates inputs, stores config in `sdata/link_conf/sta`, triggers local notifications, and delegates hardware actions through `drv_*` hooks.
- Risks/study notes: this file is state-dense and cross-cutting; the highest-risk areas in the visible code are MLO link handling, RCU ownership of beacon/template objects, AP CSA/color-change sequencing, and capability-gated branches where userspace-visible behavior changes based on many feature flags.

# Research: sources/bpf-next/net/mac80211/debugfs_netdev.c

Source group: `group-004089-a8864c28b162`
Grouped report: `Docs/researches/groups/group-004089-a8864c28b162_research.md`

## `sources/bpf-next/net/mac80211/debugfs_netdev.c`
- Purpose: per-interface and per-link debugfs implementation, including common formatter/parser plumbing for `ieee80211_sub_if_data` and `ieee80211_link_data`.
- Important symbols/configuration: `ieee80211_if_read_*` / `write_*` wrappers funnel accesses through `wiphy_locked_debugfs_{read,write}`; large macro sets generate files for rate masks, flags/state, power, SMPS, TSF, U-APSD, TDLS wider BW, active links, mesh stats/config, AQM, etc.; `ieee80211_debugfs_add_netdev()` and `ieee80211_link_debugfs_add()` build the directory layout.
- Dependencies: debugfs, wiphy-locked helper APIs, many core mac80211 entry points (`__ieee80211_request_smps_mgd`, `ieee80211_set_active_links`, `ieee80211_tx_skb`, `drv_*` debugfs hooks), and interface-type state in `ieee80211_sub_if_data`.
- Integration role: exposes live knobs per VIF/link and recreates/removes driver-owned debugfs fragments when interfaces or MLO link sets change.
- Risks: `ieee80211_if_write_link_handler()` casts `void *data` to `struct ieee80211_if_write_sdata_data` instead of `struct ieee80211_if_write_link_data`, so link-write handlers are type-mismatched and worth auditing first; many writers directly modify runtime behavior and depend on interface state checks rather than stronger transactional logic.

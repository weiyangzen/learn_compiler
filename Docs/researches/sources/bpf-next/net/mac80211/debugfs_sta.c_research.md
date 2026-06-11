# Research: sources/bpf-next/net/mac80211/debugfs_sta.c

Source group: `group-004089-a8864c28b162`
Grouped report: `Docs/researches/groups/group-004089-a8864c28b162_research.md`

## `sources/bpf-next/net/mac80211/debugfs_sta.c`
- Purpose: station and link-station debugfs support, including queueing stats, AMPDU control, airtime/AQL state, and verbose HT/VHT/HE/EHT capability dumps.
- Important symbols/configuration: station files include `flags`, `aid`, `num_ps_buf_frames`, `last_seq_ctrl`, `agg_status`, `aqm`, `airtime`, optional `aql`; link-station files include `addr` plus `{ht,vht,he,eht}_capa` and RX counters.
- Dependencies: shared formatter/debugfs helpers, `sta_info` / `link_sta_info`, driver debugfs hooks, wiphy-locked debugfs read/write helpers for BA-session control, and numerous 802.11 capability bit definitions.
- Integration role: adds debugfs trees under per-netdev `stations/`, then optionally per-link subdirectories for MLO stations; driver-specific link-station debugfs is layered on top.
- Risks: capability dump code is large and hand-decoded, so it is easy for new spec bits to lag; `agg_status` is an active control surface for starting/stopping BA sessions; `ieee80211_link_sta_debugfs_remove()` special-cases deflink by clearing `sta->debugfs_dir`, which is subtle and worth checking against station teardown ordering.

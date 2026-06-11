# Research: sources/bpf-next/net/mac80211/debugfs.c

Source group: `group-004089-a8864c28b162`
Grouped report: `Docs/researches/groups/group-004089-a8864c28b162_research.md`

## `sources/bpf-next/net/mac80211/debugfs.c`
- Purpose: creates PHY-wide debugfs files for mac80211 and implements common debugfs read/write helpers.
- Important symbols/configuration: `mac80211_format_buffer()` is the shared small-format read helper; macro families generate readonly files; writable knobs include `aqm`, `airtime_flags`, `aql_txq_limit`, `aql_enable`, `force_tx_status`, `hwflags`, and `reset` under `CONFIG_PM`.
- Dependencies: Linux debugfs, `ieee80211_local` queue/AQL/FQ state, `drv_get_stats()`, static key `aql_disable`, and wiphy/RTNL locking for reset.
- Integration role: `debugfs_hw_add()` populates the top-level per-phy debugfs tree and optional `statistics/` subtree, exposing queueing, power, hw flags, low-level stats, and test knobs.
- Risks/study notes: several writes directly mutate shared fields with minimal parsing/validation; `hwflags_write()` only handles `strict=%d` and maps `0` to setting `IEEE80211_HW_STRICT` and `1` to clearing it, which is easy to misread.

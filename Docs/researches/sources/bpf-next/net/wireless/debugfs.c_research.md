# Research: sources/bpf-next/net/wireless/debugfs.c

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/wireless/debugfs.c`
- Purpose: cfg80211 debugfs entry implementation plus helpers to run debugfs handlers under wiphy serialization.
- Important symbols: macro-generated readonly file ops (`rts_threshold`, `fragmentation_threshold`, retry limits), `ht40allow_map_read()`, `cfg80211_debugfs_rdev_add()`, and the async helpers `wiphy_locked_debugfs_read()` / `wiphy_locked_debugfs_write()`.
- Dependencies: debugfs, wiphy work queue API from `core.c`, completion synchronization, and channel data in `wiphy->bands`.
- Integration role: exposes driver/wiphy state via debugfs and provides a safe pattern for handlers that must execute while serialized against wiphy state.
- Risks: read/write helpers depend on cancellation hooks and completion ordering; incorrect handler return sizes are checked but still easy to misuse. `ht40allow_map_read()` allocates a single page buffer, so output truncation risk exists for very large channel tables.
- Study notes: the `wiphy_locked_debugfs_*` helpers are reusable patterns for any debugfs access that cannot safely inspect live state from the calling context.

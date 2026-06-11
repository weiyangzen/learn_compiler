# Research: sources/bpf-next/net/mac80211/debugfs_key.c

Source group: `group-004089-a8864c28b162`
Grouped report: `Docs/researches/groups/group-004089-a8864c28b162_research.md`

## `sources/bpf-next/net/mac80211/debugfs_key.c`
- Purpose: per-key debugfs implementation for inspecting and, in limited cases, mutating key state.
- Important symbols/configuration: macro-generated files expose `keylen`, `keyidx`, `hw_key_idx`, `flags`, `ifindex`; custom handlers expose cipher OUI/type, raw key bytes, per-cipher TX/RX packet numbers, replay counters, MIC/ICV counters, and writable `tx_spec`.
- Dependencies: `struct ieee80211_key`, cipher constants, atomic PN storage, debugfs symlink support, and shared formatter from `debugfs.c`.
- Integration role: `ieee80211_debugfs_key_add/remove()` manages per-key directories under the PHY `keys/` tree; `ieee80211_debugfs_key_update_default()` and related helpers wire per-interface symlinks to default keys.
- Risks: `key` exposes raw key material in hex, so this is strictly a debugging surface; write support is cipher-specific and intentionally rejects/ignores many cases; directory naming uses a process-global monotonic `keycount`, so names are debug identities, not stable key indexes.

# Research: sources/bpf-next/net/mac80211/debugfs.h

Source group: `group-004089-a8864c28b162`
Grouped report: `Docs/researches/groups/group-004089-a8864c28b162_research.md`

## `sources/bpf-next/net/mac80211/debugfs.h`
- Purpose: declaration wrapper for global mac80211 debugfs support.
- Important symbols/configuration: `debugfs_hw_add()` and `mac80211_format_buffer()` exist only under `CONFIG_MAC80211_DEBUGFS`; otherwise `debugfs_hw_add()` compiles to a no-op.
- Dependencies: includes `ieee80211_i.h` for `ieee80211_local`.
- Integration role: lets other compilation units call debugfs helpers without scattering `#ifdef CONFIG_MAC80211_DEBUGFS`.
- Study notes: only `mac80211_format_buffer()` lacks a non-debugfs stub because callers are also expected to be debugfs-gated.

# Research: sources/bpf-next/net/mac80211/debug.h

Source group: `group-004089-a8864c28b162`
Grouped report: `Docs/researches/groups/group-004089-a8864c28b162_research.md`

## `sources/bpf-next/net/mac80211/debug.h`
- Purpose: compile-time debug/logging facade for mac80211 subsystems.
- Important symbols/configuration: `MAC80211_*_DEBUG` macros are derived from `CONFIG_MAC80211_*_DEBUG`; `CONFIG_MAC80211_MESSAGE_TRACING` switches logging from plain `pr_*`/`wiphy_dbg()` to traced helpers; `link_*` and `link_id_*` macros are MLO-aware and prepend `[link %d]` only for MLD VIFs.
- Dependencies: uses cfg80211/wiphy logging, `ieee80211_vif_is_mld()`, and `DO_ONCE_LITE()` for `link_err_once`.
- Integration role: shared by channel-management, MLME, mesh, power-save, TDLS, STA, and other code paths that need uniform logging without open-coded MLO formatting.
- Risks/study notes: debug category enablement is compile-time, not runtime; log-site behavior differs materially with `CONFIG_MAC80211_MESSAGE_TRACING`, so debugging output volume and call stacks depend on kernel config.

# Research: sources/bpf-next/net/wireless/ibss.c

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/wireless/ibss.c`
- Purpose: cfg80211 IBSS/adhoc join/leave state management, plus WEXT compatibility helpers.
- Important symbols: join/leave core is `__cfg80211_join_ibss()`, `cfg80211_leave_ibss()`, `cfg80211_clear_ibss()`, and event path `cfg80211_ibss_joined()` / `__cfg80211_ibss_joined()`. Large `#ifdef CONFIG_CFG80211_WEXT` block handles legacy `iwconfig` flows.
- Dependencies: BSS reference/hold helpers, driver ops `join_ibss`/`leave_ibss`, nl80211 notifications, key upload/deletion, and WEXT event helpers when enabled.
- Integration role: bridges userspace join requests and driver operations, preserving cfg80211’s current BSS reference, channel/SSID state, cached keys, and DFS/QoS side effects.
- Risks: key ownership is subtle: `connect_keys` are transferred into `wdev` and must be freed on failure/leave. WEXT compatibility adds many legacy entry points with repeated leave/rejoin behavior.
- Study notes: `__cfg80211_join_ibss()` also synthesizes default basic rates if userspace omitted them; that default depends on band.

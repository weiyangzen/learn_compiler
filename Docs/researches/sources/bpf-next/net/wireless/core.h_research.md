# Research: sources/bpf-next/net/wireless/core.h

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/wireless/core.h`
- Purpose: internal cfg80211 declarations and core data structures shared across `net/wireless` translation units.
- Important symbols: `struct cfg80211_registered_device` is the central runtime object; also defines `cfg80211_event`, `cfg80211_internal_bss`, `cfg80211_cqm_config`, helper macros like `for_each_rdev`, and a large set of internal function prototypes.
- Dependencies: pulls in cfg80211 public headers, workqueue/rfkill/debugfs/list primitives, and `reg.h`.
- Integration role: establishes the internal API boundary for cfg80211 core, MLME, scan, DFS, mesh/IBSS/AP helpers, and work/event processing.
- Risks: this header exposes many mutable internals, so lock-order assumptions (`RTNL`, `wiphy.mtx`, spinlocks, RCU) are critical. `cfg80211_registered_device` layout matters because `wiphy` is last for `wiphy_priv()` style access.
- Study notes: reading this header first helps map where state actually resides: scan state, radar state, work items, registration lists, and per-wdev events.

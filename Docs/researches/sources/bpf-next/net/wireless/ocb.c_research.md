# Research: sources/bpf-next/net/wireless/ocb.c

Source group: `group-004155-5d3a60f28920`
Grouped report: `Docs/researches/groups/group-004155-5d3a60f28920_research.md`

## `sources/bpf-next/net/wireless/ocb.c`
Purpose: minimal cfg80211-side implementation of OCB (Outside the Context of a BSS) join/leave operations.

Important symbols/configuration:
- `cfg80211_join_ocb()`: validates interface type, driver capability, and `setup->chandef.chan`, then calls `rdev_join_ocb()` and caches the chosen chandef in `wdev->u.ocb.chandef`.
- `cfg80211_leave_ocb()`: validates interface type, driver capability, and current connection state, then calls `rdev_leave_ocb()` and clears cached chandef.

Dependencies:
- Uses `net/cfg80211.h` public types plus internal `nl80211.h`, `core.h`, and `rdev-ops.h`.
- Delegates actual hardware work to driver ops wrappers `rdev_join_ocb()` / `rdev_leave_ocb()`.

Integration role:
- Thin policy/state layer between nl80211/cfg80211 requests and per-driver OCB implementations.
- Cached OCB chandef is later relevant to regulatory enforcement (`reg.c` checks `wdev->u.ocb.chandef`).

Risks:
- State cache only updates on success; callers must not assume partial progress.
- OCB is hard-disabled for non-`NL80211_IFTYPE_OCB` interfaces and when drivers omit ops.

Study notes:
- This file is intentionally small; most behavior lives in driver ops and shared channel/regulatory code.
- The `lockdep_assert_wiphy()` tells you callers must already hold the wiphy lock.

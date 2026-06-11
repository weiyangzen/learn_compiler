# Research: sources/bpf-next/net/mac80211/pm.c

Source group: `group-004093-6bba90a23d0b`
Grouped report: `Docs/researches/groups/group-004093-6bba90a23d0b_research.md`

## `sources/bpf-next/net/mac80211/pm.c`
- Purpose: suspend entry logic for mac80211, including scan/ROC teardown, queue quiescing, WoWLAN handling, and driver/interface shutdown.
- Important symbols:
  - `__ieee80211_suspend()` is the full suspend pipeline.
  - `ieee80211_sched_scan_cancel()` stops scheduled scan and reports completion to cfg80211 unless already stopped.
  - `ieee80211_report_wowlan_wakeup()` is a thin exported wrapper from driver-facing `ieee80211_vif` back to cfg80211.
- Dependencies/configuration:
  - Uses scan/DFS/ROC cancel helpers, queue stop/flush helpers, dynamic PS timers/work cancellation, and station BA session teardown.
  - WoWLAN branch calls `drv_suspend(local, wowlan)` and supports three outcomes: error, disconnect-required (`err == 1`), or fully suspended in place (`err == 0`).
  - Uses memory barriers around `local->suspending`, `local->quiescing`, and `local->suspended` for cross-CPU visibility.
- Integration role: transition point from active mac80211 operation into suspended or WoWLAN mode; coordinates cfg80211-visible operations, driver expectations, and per-interface quiesce.
- Risks:
  - State flags are concurrency-sensitive; changing barrier placement or queue/timer ordering could introduce suspend races.
  - Failure path after `drv_suspend()` partially unwinds queue and BA state but not the earlier cancellations; resume/retry logic depends on broader subsystem behavior.
  - Assumes all chanctxs are released after interface removal when not using WoWLAN; `WARN_ON(!list_empty(&local->chanctx_list))` marks this invariant.
- Study notes:
  - Separate the no-open-interface fast path, WoWLAN path, and full hardware-stop path.
  - The file is intentionally narrow: suspend is here, resume is delegated to reconfiguration code elsewhere.

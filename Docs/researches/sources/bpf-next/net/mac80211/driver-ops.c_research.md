# Research: sources/bpf-next/net/mac80211/driver-ops.c

Source group: `group-004089-a8864c28b162`
Grouped report: `Docs/researches/groups/group-004089-a8864c28b162_research.md`

## `sources/bpf-next/net/mac80211/driver-ops.c`
- Purpose: out-of-line wrappers around `local->ops` callbacks, adding tracing, lock assertions, state bookkeeping, and some debugfs coordination.
- Important symbols/configuration: lifecycle wrappers (`drv_start/stop`, interface add/remove/change), STA state transitions, TSF ops, chanctx assign/unassign/switch, link info updates, and link-set change helpers are the main non-inline entry points here.
- Dependencies: `trace.h`, `check_sdata_in_driver()`/`get_bss_sdata()` from `driver-ops.h`, debugfs helper modules, and the driver ops table in `ieee80211_local`.
- Integration role: central driver boundary for code paths that need more than a thin inline wrapper, especially where state bits (`started`, `IEEE80211_SDATA_IN_DRIVER`, `driver_present`) or debugfs side effects must be synchronized with driver callbacks.
- Risks: several paths intentionally modify mac80211-visible state before/after driver calls, so ordering matters; chanctx switching also flips `driver_present` state on success, making this file part of the chanctx ownership contract.

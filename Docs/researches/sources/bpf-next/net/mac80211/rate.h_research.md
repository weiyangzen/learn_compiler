# Research: sources/bpf-next/net/mac80211/rate.h

Source group: `group-004093-6bba90a23d0b`
Grouped report: `Docs/researches/groups/group-004093-6bba90a23d0b_research.md`

## `sources/bpf-next/net/mac80211/rate.h`
- Purpose: internal header for the mac80211 rate-control core and RC algorithm integration points.
- Important symbols:
  - `struct rate_control_ref` pairs a `rate_control_ops` vtable with algorithm-private state.
  - Declares core entry points: `rate_control_get_rate()`, `rate_control_tx_status()`, `rate_control_rate_init()`, `rate_control_rate_update()`, `ieee80211_init_rate_ctrl_alg()`, `rate_control_deinitialize()`.
  - Inline helpers wire STA allocation/free/debugfs to algorithm methods: `rate_control_alloc_sta()`, `rate_control_free_sta()`, `rate_control_add_sta_debugfs()`, `rate_control_add_debugfs()`.
- Dependencies/configuration:
  - Includes internal mac80211 headers plus `driver-ops.h` because rate update paths call back into drivers.
  - `CONFIG_MAC80211_DEBUGFS` gates debugfs helpers and `rcname_ops`.
  - `CONFIG_MAC80211_RC_MINSTREL` provides stubbed vs real `rc80211_minstrel_init/exit`.
- Integration role: contract between mac80211 core and RC implementations; most algorithm-specific modules include this.
- Risks:
  - Inline `rate_control_free_sta()` assumes `sta->rate_ctrl` and method pointers are valid.
  - Debugfs helpers silently no-op under config guards, so instrumentation presence is build-dependent.
- Study notes:
  - This header is small but defines the control surface used throughout `rate.c` and minstrel files.
  - The minstrel init/exit stubs show how build-time RC selection is modularized.

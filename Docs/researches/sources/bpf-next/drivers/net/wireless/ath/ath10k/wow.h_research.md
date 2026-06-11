# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/wow.h

Source group: `group-002728-4d038dc4c265`
Grouped report: `Docs/researches/groups/group-002728-4d038dc4c265_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/wow.h`
- Purpose: small PM-facing header for ath10k WoWLAN state and public entry points.
- Important symbols:
  - `struct ath10k_wow`: stores `max_num_patterns`, a `wakeup_completed` completion, and the mutable `wiphy_wowlan_support` exported to cfg80211.
  - Under `CONFIG_PM`: declarations for `ath10k_wow_init()`, `ath10k_wow_op_suspend()`, `ath10k_wow_op_resume()`, `ath10k_wow_op_set_wakeup()`.
  - Without `CONFIG_PM`: only `ath10k_wow_init()` is stubbed to `0`.
- Dependencies/configuration:
  - Compile-time behavior is gated by `CONFIG_PM`.
  - Depends on upstream types like `struct completion`, `struct wiphy_wowlan_support`, `struct ieee80211_hw`, and `struct ath10k` being available from including headers.
- Integration role:
  - Exposes the interface implemented by `wow.c` to the rest of ath10k/mac80211 glue.
  - Carries the driver-owned WOW state that `wow.c` updates during init/suspend/resume.
- Risks:
  - Only `ath10k_wow_init()` has a non-PM stub here; other callers must already be PM-guarded elsewhere.
  - The struct is minimal, so most WOW state lives outside it (`ar->target_suspend`, `ar->nlo_enabled`, firmware service map), which means reasoning about WOW behavior requires cross-file context.
- Study notes:
  - Treat this as the public contract for `wow.c`, not as a self-contained subsystem description.

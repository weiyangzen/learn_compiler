# Research: sources/bpf-next/drivers/net/wireless/ath/hw.c

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/hw.c`
- Purpose: Shared ATH hardware helpers for BSSID mask programming and cycle-counter accounting.
- Important symbols: `ath_hw_setbssidmask()`, `ath_hw_cycle_counters_update()`, `ath_hw_get_listen_time()`.
- Dependencies/config: `ath.h`, register offsets in `reg.h`, device-specific `common->ops->read/write`.
- Integration role: Common utility layer used by hardware-specific ATH drivers to program registers and derive ANI/survey timing.
- Risks: `ath_hw_cycle_counters_update()` must run under `common->cc_lock` per comment. BSSID mask semantics are subtle and intentionally imperfect for multi-BSS filtering.
- Study notes: The long comment on BSSID masks is the main design documentation; it explains why some non-local frames may still be ACKed.

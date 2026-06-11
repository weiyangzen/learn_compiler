# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_wow.c

Source group: `group-002757-0263cfbacc03`
Grouped report: `Docs/researches/groups/group-002757-0263cfbacc03_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_wow.c`
- Purpose: AR9003 Wake-on-Wireless support: entering WoW sleep, building keep-alive traffic, programming user patterns, decoding wake reasons, and restoring state on wake.
- Important symbols: `ath9k_hw_wow_apply_pattern()` writes pattern/mask RAM and length fields; `ath9k_hw_wow_enable()` programs PME, beacon miss, magic packet, keep-alive, and sleep behavior; `ath9k_hw_wow_wakeup()` decodes/clears wake events. Helpers `ath9k_hw_set_sta_powersave()`, `ath9k_hw_set_powermode_wow_sleep()`, and `ath9k_wow_create_keep_alive_pattern()` manage low-power entry details.
- Dependencies: `ath9k.h`, `reg.h`, `reg_wow.h`, `hw-ops.h`, revision-specific TSF2/direct-connect handling, PCIe-only WA register logic, and MCI coexistence helpers (`ath9k_hw_mci_is_enabled()`, `ar9003_mci_state()`).
- Integration role: this is the suspend/resume side of ath9k power management for AR9003. It bridges MAC WoW pattern hardware, PCIe PME signaling, and coexistence-aware power state entry.
- Risks: the MCI power-save gate depends on `ar9003_mci_state(ah, MCI_STATE_GET_WLAN_PS_STATE)`, but the visible MCI state switch in this subset does not implement that case, so current visible behavior collapses to the default return path; pattern programming assumes caller-supplied buffers are already sized/padded to hardware granularity; WoW setup is register-heavy and highly revision-specific.
- Study notes: read the flow as `apply_pattern`/event-mask accumulation -> `wow_enable` programming -> host wakeup via `wow_wakeup`. The cross-file dependency on MCI state handling is worth checking first if debugging coexistence + WoW interactions.

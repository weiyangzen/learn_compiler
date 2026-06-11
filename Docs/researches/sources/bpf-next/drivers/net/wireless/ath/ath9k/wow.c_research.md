# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/wow.c

Source group: `group-002764-61ce7ce21b00`
Grouped report: `Docs/researches/groups/group-002764-61ce7ce21b00_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/wow.c`
Purpose: high-level WoWLAN suspend/resume support and trigger/pattern setup. Important symbols: advertised capability tables (`ath9k_wowlan_support*`), trigger mapping in `ath9k_wow_map_triggers()`, default disassoc/deauth pattern builder, user-pattern uploader, and the suspend/resume hooks that reprogram interrupts, stop BT coexistence, and call `ath9k_hw_wow_enable/wakeup`. Dependencies/integration: uses cfg80211 WoW descriptors, `reg_wow.h`-backed hardware helpers, driver mutex/PCU lock/tasklets, and chip revision gates in `ath9k_init_wow()`. Risks/study notes: multivif/multichannel cases are explicitly rejected; suspend path rewrites interrupt masks and kills the interrupt tasklet, so resume correctness depends on restoring `wow_intr_before_sleep`.

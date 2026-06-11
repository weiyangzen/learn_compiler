# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/sta.c

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/sta.c`
- Purpose: major mac80211 operations implementation for interface lifecycle, BSS changes, PM, beacon/filter behavior, station/link management, AP start/stop, IBSS join/leave, TIM updates, and thermal suspend/resume handling.
- Important symbols: `wfx_configure_filter()`, `wfx_update_pm()`, `wfx_conf_tx()`, `wfx_reset()`, `wfx_sta_add()/remove()`, `wfx_start_ap()/stop_ap()`, `wfx_join()/wfx_join_finalize()`, `wfx_bss_info_changed()`, `wfx_set_tim()`, `wfx_suspend_resume_mc()`, and PM/WoWLAN stubs.
- Integration/risk/study notes: this is the policy-heavy half of the driver, bridging mac80211 state to firmware settings. Risks include complex sequencing around join/reset/scan/PM, beacon filter toggling during association, link-ID bookkeeping, and many operations depending on correct vif/channel state not locally validated. Study with `main.c`, `scan.c`, `hif_tx*.c`, and `queue.c`.

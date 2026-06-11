# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/pm.c

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/pm.c`
- Implements CW1200 WoWLAN/suspend logic above the shared BH and WSM layers.
- Key responsibilities are stay-awake timer management, suspend eligibility (`cw1200_can_suspend()`), suspend state capture, filter programming for WoW, BH suspension/resumption, delayed-work cancellation/restoration, and legacy power-save mode switching during suspend.
- Depends on `sta.h`, `bh.h`, `hwbus.h`, `cw1200_common` PM fields, and several WSM filter/PM APIs.
- Integration role: this sits between mac80211 suspend hooks in `main.c`/transport drivers and the runtime worker/scan/join machinery.
- Risks/study notes: suspend correctness depends on many shared states (`scan.lock`, `conf_mutex`, `hw_bufs_used`, delayed works). `state->prev_ps_mode` is only explicitly set in one branch, so resume behavior is worth auditing when no PS-mode transition occurred.

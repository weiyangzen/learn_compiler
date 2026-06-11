# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/event.c

Source group: `group-002913-0c8f9895a9ef`
Grouped report: `Docs/researches/groups/group-002913-0c8f9895a9ef_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/event.c`
Purpose: mailbox-event handling for wl1251 firmware notifications, especially scan completion, power-save reports, beacon loss, regained BSS, and RSSI threshold events.

Important symbols/configuration: `wl1251_event_process()` masks `events_vector` with inverse `events_mask` and dispatches recognized events; `wl1251_event_scan_complete()` reports hardware scan completion to mac80211 and may restore idle power-save mode; `wl1251_event_ps_report()` retries failed PSM entry up to `WL1251_PSM_ENTRY_RETRIES`; `wl1251_event_wait()` polls mailbox memory for specific event bits; `wl1251_event_unmask()` programs firmware masks through ACX; `wl1251_event_handle()` reads one mailbox, processes it, then ACKs via interrupt trigger.

Dependencies: event mailbox layout/constants from `event.h`, memory/register IO, power-save logic, mac80211/cfg80211 notification APIs.

Integration role: firmware async-event bridge for wl1251, turning mailbox bits into driver state transitions and stack notifications.

Risks: event handling is selective, so unrecognized bits are effectively ignored here; mailbox handling is manual and polling-based in `event_wait`; PS mode retry logic is bounded but stateful; correctness depends on consistent `wl->event_mask`, `wl->scanning`, `wl->psm_requested`, and `wl->vif` state.

Study notes: focus on `events_vector & ~events_mask` and the scan/PS/beacon-loss paths, since those appear to drive the main runtime interactions with mac80211.

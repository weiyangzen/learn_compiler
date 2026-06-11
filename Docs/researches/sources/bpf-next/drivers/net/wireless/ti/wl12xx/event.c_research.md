# Research: sources/bpf-next/drivers/net/wireless/ti/wl12xx/event.c

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/event.c`
- Purpose: wl12xx mailbox event decoding and event-wait adaptation on top of wlcore.
- Important symbols/config: `wl12xx_wait_for_event()` maps generic wlcore wait events to wl12xx mailbox bits; `wl12xx_process_mailbox_events()` masks `events_vector` against firmware `events_mask` and dispatches scan, RSSI, BA, channel switch, retry, inactive-station, and ROC notifications.
- Dependencies/integration: depends on `struct wl12xx_event_mailbox`, wlcore event helpers, and scan helpers.
- Risks/study notes: dispatch is bit-driven and tolerant of unknown bits by omission; if firmware adds events without driver updates they are silently ignored.

# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/event.c

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/event.c`
Processes wl18xx mailbox events and maps a small subset of abstract wait events to concrete firmware bits. `wl18xx_process_mailbox_events()` decodes scan completion, time sync, radar detection, scheduled-scan report/completion, RSSI/SNR triggers, BA constraints, BSS loss, channel switch completion, dummy packet, TX-failure, inactive station, ROC completion, smart-config sync/decode, FW logger, and RX BA window-size changes. It depends on `struct wl18xx_event_mailbox`, wlcore event helpers, cfg80211 vendor events, mac80211 station lookup/BA teardown, and scan callbacks. Risks/study notes: mailbox data is trusted heavily; RX BA resize handling dereferences `wl->links[link_id]` and found station state, so link bookkeeping consistency matters.

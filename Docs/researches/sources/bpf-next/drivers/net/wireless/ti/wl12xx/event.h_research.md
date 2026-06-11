# Research: sources/bpf-next/drivers/net/wireless/ti/wl12xx/event.h

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/event.h`
- Purpose: wl12xx mailbox event bit definitions and mailbox structure layout.
- Important symbols/config: event bit constants `*_EVENT_ID` map to mailbox `events_vector`; `struct wl12xx_event_mailbox` is the packed firmware-to-host notification block.
- Dependencies/integration: used by `event.c` and wlcore allocation in `main.c` (`sizeof(struct wl12xx_event_mailbox)`).
- Risks/study notes: packed mailbox layout is firmware ABI. Several fields are role/bitmap encoded and need matching interpretation in dispatch code.

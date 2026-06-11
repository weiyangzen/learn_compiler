# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/event.h

Source group: `group-002913-0c8f9895a9ef`
Grouped report: `Docs/researches/groups/group-002913-0c8f9895a9ef_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/event.h`
Purpose: definitions for wl1251 event mailbox bit assignments, mailbox layout, PS event statuses, and event-handling prototypes.

Important symbols/configuration: the main enum assigns event bits such as `SCAN_COMPLETE_EVENT_ID`, `PS_REPORT_EVENT_ID`, `SYNCHRONIZATION_TIMEOUT_EVENT_ID`, `BSS_LOSE_EVENT_ID`, and RSSI/BT-related events; `struct event_mailbox` is the packed firmware mailbox layout read by `event.c`; PS report status codes are enumerated separately.

Dependencies: standard kernel bit macros and packed types; function prototypes expect `struct wl1251`.

Integration role: firmware ABI description for asynchronous wl1251 events and mailbox parsing.

Risks: mailbox layout is firmware-facing and must stay exact; many events exist but only a subset is acted on in `event.c`.

Study notes: pair this with `event.c` to see which mailbox fields are operationally consumed versus merely defined.

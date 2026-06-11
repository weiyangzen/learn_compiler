# Research: sources/bpf-next/include/net/netevent.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netevent.h`
Purpose: generic network event notifier API. Important symbols are `struct netevent_redirect`, `enum netevent_notif_type`, and register/unregister/call notifier prototypes. Dependencies are notifier chains plus `dst_entry`/`neighbour`; integration role is a cross-subsystem event bus for neighbor updates, redirects, multipath hash changes, etc. Study note: event payload type depends entirely on the enum value.

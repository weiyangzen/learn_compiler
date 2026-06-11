# Research: sources/bpf-next/include/trace/events/nbd.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/nbd.h`
- Purpose: traces NBD transport send/receive milestones and request-send activity.
- Important symbols: `nbd_transport_event` class reused for header/payload send/receive, plus `nbd_send_request` via `NBD_DEFINE_EVENT`, optionally `DEFINE_EVENT_WRITABLE`.
- Dependencies/integration: depends on block request structures and `struct nbd_request`; build-time `DEFINE_EVENT_WRITABLE` support changes the macro expansion.
- Risk/study note: `nbd_send_request` deliberately stores `nbd_request = NULL` and logs only device index plus block request pointer, so deeper request metadata must come from other code paths.

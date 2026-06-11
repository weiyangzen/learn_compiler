# Research: sources/bpf-next/net/tipc/subscr.c

Source group: `group-004151-a8cc52c5ae6e`
Grouped report: `Docs/researches/groups/group-004151-a8cc52c5ae6e_research.md`

## `sources/bpf-next/net/tipc/subscr.c`
Implements topology/name-table subscription objects and event delivery for the TIPC topology server. Main symbols are `tipc_sub_subscribe()`, `tipc_sub_unsubscribe()`, `tipc_sub_report_overlap()`, the overlap test, timer-based timeout handling, and kref-based lifetime management.

Dependencies are the name table and topology server queueing (`tipc_nametbl_subscribe*`, `tipc_topsrv_queue_evt()`), plus endian-conversion helpers defined in `subscr.h`. Risks/study notes: event emission is guarded by `sub->lock` and `inactive`, but correctness depends on consistent timeout/unsubscribe races and on filter interpretation (`TIPC_SUB_PORTS`, scope bits) matching legacy user-endian subscription formats.

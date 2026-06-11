# Research: sources/bcc/tools/rdmaucma.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/rdmaucma.py`
Purpose: traces RDMA userspace connection-manager events and prints local/remote IPv4 or IPv6 endpoints with event type. Important symbols: perf outputs `ipv4_events`/`ipv6_events`, probe `trace_ucma_event_handler`, event-name lookup list `rdma_cm_event`, and family-specific printers using `inet_ntop`. Dependencies/integration: hooks kernel function `ucma_event_handler`, reads `rdma_cm_id->route.addr.{src,dst}_addr`, and depends on RDMA headers. Risks/study notes: returns `-EPROTONOSUPPORT` for unknown families but user space ignores that; IPv6 handling reads packed address data correctly, but printed timestamps are encoded bytes in formatting calls, reflecting Python 2 compatibility baggage.

# Research: sources/bpf-next/net/xfrm/trace_iptfs.h

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/trace_iptfs.h`
- Purpose: defines tracepoints for IPTFS enqueue/dequeue, fragmentation, reorder/timer events, and SKB shape diagnostics.
- Important symbols: `TRACE_EVENT(iptfs_egress_recv)`, event classes `iptfs_ingress_preq_event`, `iptfs_ingress_postq_event`, `iptfs_timer_event`, and concrete events like `iptfs_enqueue`, `iptfs_no_queue_space`, `iptfs_first_fragmenting`, `iptfs_ingress_nth_add`, `iptfs_timer_expire`.
- Dependencies: consumes `struct xfrm_iptfs_data`, `struct sk_buff`, IP header helpers, and tracepoint infrastructure; included by `xfrm_iptfs.c` with `CREATE_TRACE_POINTS`.
- Integration role: gives observability into IPTFS queue pressure, fragment sharing/copying decisions, and timing behavior without changing fast-path logic.
- Risks/study notes: trace formatting touches low-level SKB internals such as page addresses and frag metadata, so it is diagnostic-only and tied closely to current memory layout expectations; useful first stop when validating reorder/aggregation behavior.

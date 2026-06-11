# Research: sources/bpf-next/include/trace/events/qdisc.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/qdisc.h`
Purpose: traces qdisc enqueue/dequeue/drop/reset/create/destroy operations. Important symbols/configuration: `DEFINE_QDISC_DROP_REASON` is reused first to export drop enums and then to print symbolic reasons; events expose qdisc handle/parent, TX queue state, skb address, ifindex, and qdisc kind strings. Dependencies: `linux/skbuff.h`, `linux/netdevice.h`, `linux/tracepoint.h`, `linux/ftrace.h`, `linux/pkt_sched.h`, and `net/sch_generic.h`. Integration role: common network scheduler observability surface, especially for packet drops and queue behavior. Risks/study notes: `qdisc_dequeue` intentionally forces `packets=0` when `skb==NULL`, which encodes extra semantics in assignment logic, and event consumers must handle differing device-nullability across operations.

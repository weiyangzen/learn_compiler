# Research: sources/bpf-next/net/netfilter/nfnetlink_queue.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nfnetlink_queue.c`
Implements NFQUEUE packet handoff and reinjection. Per-net `nfqnl_instance` queues own packet maps (`rhashtable`) and pending lists; enqueue paths build packet netlink messages with optional payload, conntrack, secctx, UID/GID, bridge metadata, and GSO segmentation handling, while verdict handlers locate queued entries, optionally rewrite payload/mark/priority/conntrack state, and reinject through `nf_reinject()`. Integration touches the core queue handler (`nf_register_queue_handler`), device/netlink notifiers, `/proc/net/netfilter/nfnetlink_queue`, and conntrack update hooks; risks/study notes: unconfirmed conntrack references are a key concurrency hazard, fail-open is configurable, queue ownership is bound to one portid, and batch verdicts apply to all IDs up to `maxid`.

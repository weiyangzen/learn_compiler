# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_lblcr.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_lblcr.c`
Implements `lblcr`, a replication variant of LBLC where each destination IP maps to a set of backend servers instead of one backend, allowing locality plus limited spreading. Important structures are `ip_vs_dest_set` and `ip_vs_lblcr_entry`; selection uses `ip_vs_dest_set_min/max`, scheduling uses cached set reuse plus overload-triggered insertion of a new least-loaded dest, and a time-based cleanup shrinks replicated sets after `lblcr_expiration`. Dependencies mirror LBLC: IPVS core, RCU, timers, per-netns sysctl, and destination refcounting; its integration role is a stateful scheduler module with service init/teardown and netns sysctl lifecycle. Risks center on set mutation under spinlock versus RCU readers, refcount correctness for replicated dests, and complexity from two expiration layers: entry-table GC and per-entry replicated-set trimming.

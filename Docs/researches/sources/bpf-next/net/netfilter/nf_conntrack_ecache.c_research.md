# Research: sources/bpf-next/net/netfilter/nf_conntrack_ecache.c

Source group: `group-004107-542d3fa1039b`
Grouped report: `Docs/researches/groups/group-004107-542d3fa1039b_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_ecache.c`
- Purpose: event cache/delivery layer for conntrack and expectation notifications, including retry handling for failed destroy events.
- Important symbols/configuration: per-net ecache lives in `nf_conntrack_net.ecache`; `nf_conntrack_eventmask_report()` emits or records missed events, `nf_ct_deliver_cached_events()` flushes cached bits, `nf_conntrack_ecache_work()` schedules deferred destroy retries, and `nf_ct_ecache_ext_add()` decides when to allocate the ecache extension based on sysctl/listener state.
- Dependencies/integration/risk/study notes: depends on notifier registration in `net->ct.nf_conntrack_event_cb`, the ecache extension, delayed work, and RCU. Risks are missed-event bookkeeping under notifier failure, destroy retry congestion, and subtle semantics of `sysctl_events` autodetect mode. Study notifier registration and destroy retry path together.

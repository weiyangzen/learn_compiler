# Research: sources/bpf-next/include/net/ip_vs.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/ip_vs.h`
Massive internal contract for IPVS load balancing: protocol/parser helpers, connection/service/destination/scheduler/persistence/app structs, resizable hash-table walkers, estimator machinery, sync daemon state, sysctl accessors, and forwarding/xmit hooks. It depends on netfilter/conntrack, IPv4/IPv6 helpers, timers/workqueues, siphash, and namespace infrastructure; integration-wise it is the backbone joining control plane, connection tracking, schedulers, estimators, sync replication, and data-plane packet mangling. Risks are very high: pervasive RCU/refcount/timer interplay, dynamic hash-table resizing macros, many CONFIG-specific stubs, and packed/stateful structs (`ip_vs_conn`, `ip_vs_rht`, `netns_ipvs`) that are easy to misuse; study lookup/hash semantics, service/dest ownership, estimator threading, and IPv4/IPv6 split behavior before implementation files.

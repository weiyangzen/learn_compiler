# Research: sources/bpf-next/net/core/page_pool_user.c

Source group: `group-004050-cf5c8ec07820`
Grouped report: `Docs/researches/groups/group-004050-cf5c8ec07820_research.md`

## `sources/bpf-next/net/core/page_pool_user.c`
- Purpose: user-visible page-pool registry, netlink query/notification support, and netdevice-unregister handling for visible/orphaned/invisible pool states.
- Important symbols: global `page_pools` XArray plus `page_pools_lock`; `netdev_nl_page_pool_get_do()` / `_dump()` generic lookup/dump helpers; `page_pool_nl_fill()` and `page_pool_nl_stats_fill()` serialize identity, ifindex, NAPI ID, inflight memory, detach time, stats, and memory-provider-specific netlink payload; `page_pool_list()`, `page_pool_detached()`, `page_pool_unlist()` maintain registry and emit notifications; unregister helpers move pools to loopback or wipe them.
- Dependencies/config: generic netlink family/attrs from `netdev-genl-gen.h`, page-pool stats APIs, rtnl + mutex ordering, and device-local `page_pools` hlist.
- Integration role: converts internal page pools into stable-ish user-space objects addressable by ID and observable across device lifetime transitions.
- Risks: visibility semantics are nuanced; access checks are namespace-based and require pools to remain hashed; unregister path rehomes pools onto loopback to preserve observability until final detach.
- Study notes: read the state model comment at the top first; it explains why loopback is used as an orphan container.

# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_lblc.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_lblc.c`
Implements the `lblc` scheduler: cache a destination per target IP (`ip_vs_lblc_entry`) and reuse it until the cached dest is unavailable, quiesced, or overloaded relative to another lightly loaded server. Core pieces are the per-service hash table `ip_vs_lblc_table`, lookup/update helpers (`ip_vs_lblc_get/new/hash/del`), the weighted least-conn fallback `__ip_vs_lblc_schedule`, and periodic GC via `periodic_timer`; tunables include `CONFIG_IP_VS_LBLC_TAB_BITS`, `DEFAULT_EXPIRATION`, `ENTRY_TIMEOUT`, and sysctl `lblc_expiration`. It depends on IPVS service/destination primitives, RCU list traversal, timers, and optional per-netns sysctl registration; integration is through `ip_vs_scheduler` callbacks plus `pernet_operations`. Main risks are concurrency around cache entry replacement and deferred free, stale `lastuse` updates done under read-side protection, and timer/flush interactions guarded by `tbl->dead` and `timer_shutdown_sync`.

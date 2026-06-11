# Research: sources/bpf-next/net/bridge/br_multicast_eht.c

Source group: `group-004039-c688d41d812b`
Grouped report: `Docs/researches/groups/group-004039-c688d41d812b_research.md`

## `sources/bpf-next/net/bridge/br_multicast_eht.c`
- Purpose: per-host source-filter tracking for bridge multicast fast-leave/EHT behavior. It augments a port-group with host-specific include/exclude state using RB trees and timers, enabling more precise `(host, source)` expiration and source deletion.
- Important symbols/config:
  - Lookup/create helpers for two RB-tree hierarchies:
    - host tree: `br_multicast_eht_host_lookup()`, `__eht_lookup_create_host()`
    - source-set tree: `br_multicast_eht_set_lookup()`, `__eht_lookup_create_set()`, `__eht_lookup_create_set_entry()`
  - Cleanup/lifetime: `br_multicast_eht_clean_sets()`, `br_multicast_del_eht_set()`, `br_multicast_destroy_eht_set_entry()`, `br_multicast_destroy_eht_set()`.
  - Report handling front door: `br_multicast_eht_handle()`, which dispatches to IPv4/IPv6 handlers only when `BR_MULTICAST_FAST_LEAVE` is set on the port.
  - Filter-mode transitions: `br_multicast_eht_allow()`, `br_multicast_eht_block()`, `br_multicast_eht_inc()`, `br_multicast_eht_exc()`, plus `br_eht_convert_host_filter_mode()`.
  - Config entry point: `br_multicast_eht_set_hosts_limit()` updates per-port host tracking limit.
- Dependencies visible here:
  - Tightly coupled to `br_multicast.c` helpers: `br_multicast_del_group_src()`, `br_multicast_find_group_src()`, `br_multicast_gmi()`, `br_multicast_lmqt()`, host-limit counters from `br_private_mcast_eht.h`.
  - Uses the bridge multicast GC workqueue/list for deferred destruction.
  - IPv6 support is again conditional.
- Integration role:
  - Called from the IGMPv3/MLDv2 state-machine paths in `br_multicast.c` to maintain per-host source sets in parallel with the main port-group source list.
  - Can trigger deletion of `net_bridge_group_src` entries when the last EHT set entry disappears, which feeds back into multicast forwarding state.
- Risks/hot spots:
  - Three linked data structures must stay consistent: host RB tree, source-set RB tree, and host-entry hlist. Bugs here would leak entries or delete live sources.
  - Zero-source sentinel handling is special-cased (`allow_zero_src`) and directly affects EXCLUDE semantics.
  - Limit enforcement is split between per-port host limit and `PG_SRC_ENT_LIMIT`; off-by-one mistakes would be easy.
- Study notes:
  - Model it as `host -> many source-set memberships`, with one global set object per source and one entry per `(source, host)` pair.
  - The main semantic difference from core multicast code is that EHT tracks host-level filter modes, not just port-group aggregate state.

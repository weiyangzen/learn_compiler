# Research: sources/bpf-next/net/bridge/br_multicast.c

Source group: `group-004039-c688d41d812b`
Grouped report: `Docs/researches/groups/group-004039-c688d41d812b_research.md`

## `sources/bpf-next/net/bridge/br_multicast.c`
- Purpose: core Linux bridge multicast snooping/control plane for IGMP/MLD. It owns MDB entry lifecycle, per-port/per-VLAN multicast membership state, querier/router election state, query generation, report/leave parsing, forwarding state updates, and multicast stats.
- Important symbols/config:
  - `br_mdb_rht_params`, `br_sg_port_rht_params`: rhashtable layouts for multicast DB entries and `(S,G,port)` lookups.
  - MDB lookup/create/delete path: `br_mdb_ip_get*()`, `br_multicast_new_group()`, `br_multicast_del_mdb_entry()`, `br_multicast_del_pg()`.
  - Port/source state objects: `net_bridge_port_group`, `net_bridge_group_src`; source-specific forwarding maintained by `br_multicast_fwd_src_*()` and IGMPv3/MLDv2 state-machine helpers like `br_multicast_isexc()`, `br_multicast_toin()`, `br_multicast_toex()`, `br_multicast_block()`.
  - Query generation: `br_ip4_multicast_alloc_query()`, `br_ip6_multicast_alloc_query()`, `__br_multicast_send_query()`, `br_multicast_send_query()`.
  - Router/querier handling: `br_multicast_select_querier()`, `br_multicast_mark_router()`, `br_multicast_set_router()`, `br_multicast_set_port_router()`, `br_multicast_set_querier()`.
  - Config/state toggles: `BROPT_MULTICAST_ENABLED`, `BROPT_MCAST_VLAN_SNOOPING_ENABLED`, `BROPT_MULTICAST_STATS_ENABLED`, `BROPT_HAS_IPV6_ADDR`, IGMP version 2/3 and MLD version 1/2 setters.
- Dependencies visible here:
  - Heavy use of bridge-private types/helpers from `br_private.h` and EHT hooks from `br_private_mcast_eht.h`.
  - Linux timer, RCU, rhashtable, workqueue, switchdev, netfilter bridge hooks, IGMP/MLD/IP/IPv6 helpers.
  - IPv6 paths are compiled conditionally under `CONFIG_IPV6`.
- Integration role:
  - Receive path entry is `br_multicast_rcv()`, which selects bridge or VLAN multicast context and dispatches to IPv4/IPv6 handlers.
  - Query packets are injected either to a port device through `NF_HOOK(..., NF_BR_LOCAL_OUT, ...)` or locally looped with `netif_rx()`.
  - Switchdev notifications propagate multicast-disabled and router-role state to hardware offload.
  - Exports bridge-facing helpers such as `br_multicast_enabled()`, `br_multicast_router()`, adjacency/querier/router queries, and stats accessors.
- Risks/hot spots:
  - Concurrency is nontrivial: many paths require `br->multicast_lock`, but some context resolution also uses RCU because VLAN snooping can change underneath timers.
  - Timer/state interaction is pervasive; deletion is deferred through `mcast_gc_work` plus `kfree_rcu`, so lifetime bugs would be subtle.
  - IGMPv3/MLDv2 source-filter state machines are dense and easy to regress, especially EXCLUDE/INCLUDE transitions and automatic `STAR_EXCL` `(S,G)` replication.
  - Feature gating is spread across bridge-wide, port, and VLAN-local contexts; wrong context selection would silently corrupt membership/accounting.
- Study notes:
  - Read this as four layers: MDB storage, port/source state machines, querier/router state, then config/toggle/stat plumbing.
  - `br_multicast_pg_to_port_ctx()` and `br_multicast_ctx_should_use()` are key to understanding VLAN-snooping behavior.
  - The IGMPv3/MLDv2 handlers (`br_ip4_multicast_igmp3_report()`, `br_ip6_multicast_mld2_report()`) are the main control-flow hubs for source-specific multicast.

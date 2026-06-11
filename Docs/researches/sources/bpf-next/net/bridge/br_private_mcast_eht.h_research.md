# Research: sources/bpf-next/net/bridge/br_private_mcast_eht.h

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_private_mcast_eht.h`
- Purpose: defines multicast Explicit Host Tracking private structures and small helpers used by IGMP/MLD snooping code.
- Important symbols/config: `BR_MCAST_DEFAULT_EHT_HOSTS_LIMIT`, `union net_bridge_eht_addr`, `struct net_bridge_group_eht_host`, `struct net_bridge_group_eht_set_entry`, `struct net_bridge_group_eht_set`, and helpers like `br_multicast_eht_hosts_over_limit()` / `_inc()` / `_dec()`.
- Dependencies/integration/risk notes: active only under `CONFIG_BRIDGE_IGMP_SNOOPING`; `br_netlink.c` exposes per-port host limit/count attrs that reflect this state. The RB-tree plus timer-based structures imply nontrivial lifetime management, and the fast-leave deletion heuristic depends on EHT trees being accurate.

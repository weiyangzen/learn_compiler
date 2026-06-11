# Research: sources/bpf-next/include/net/if_inet6.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/if_inet6.h`
- Purpose: core IPv6 per-interface, address, multicast, and anycast runtime structure definitions.
- Important symbols: `struct inet6_ifaddr`, `ifmcaddr6`, `ifacaddr6`, `inet6_dev`, multicast socket/source-filter lists, and mapping helpers like `ipv6_eth_mc_map()`.
- Dependencies/integration: tightly coupled to IPv6 addrconf, MLD, neighbor parameters, SNMP stats, timers/workqueues, and `net_device`.
- Risks/study notes: many objects are refcounted and RCU-protected simultaneously; `inet6_dev` is large and synchronization-heavy, so understanding which list/lock protects which field is essential.

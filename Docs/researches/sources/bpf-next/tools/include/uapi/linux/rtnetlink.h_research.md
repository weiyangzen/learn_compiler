# Research: sources/bpf-next/tools/include/uapi/linux/rtnetlink.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/rtnetlink.h`
- Purpose: core rtnetlink UAPI defining message types, route/link/tc message headers, route attributes, nexthop structures, and multicast groups.
- Important symbols: `RTM_*` message enum, `struct rtattr` and `RTA_*` helpers, `struct rtmsg`, route types/protocols/scopes/flags, `struct rtnexthop` and `RTNH_*`, `struct ifinfomsg`, `struct tcmsg`, `TCA_*`, `rtnetlink_groups`.
- Dependencies: `<linux/netlink.h>`, `<linux/if_link.h>`, `<linux/if_addr.h>`, `<linux/neighbour.h>`.
- Integration role: foundational ABI for route, address, neighbor, traffic-control, and link management via netlink sockets.
- Risks: parsing relies on length/alignment macros; same header serves many families, so field meaning is message-type-dependent; tc attributes here are only the outer envelope and need `pkt_sched.h`/`pkt_cls.h`.
- Study notes: `TCM_IFINDEX_MAGIC_BLOCK` is the shared-block tc control escape hatch; user/group constants exist in both legacy bitmap and enum form for compatibility.

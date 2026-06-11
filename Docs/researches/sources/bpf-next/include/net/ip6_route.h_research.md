# Research: sources/bpf-next/include/net/ip6_route.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/ip6_route.h`
Exposes higher-level IPv6 route lookup/output/input APIs and helper policy around source selection, PMTU, default routers, redirect handling, and route dumping. Important symbols are lookup flags (`RT6_LOOKUP_F_*`), `route_info`, helpers like `rt6_need_strict`, `rt6_qualify_for_ecmp`, `ip6_route_get_saddr`, destination-cache helpers, and nexthop/PMTU utilities; it depends directly on `ip6_fib.h`, socket/flow types, lwtunnel, and nexthop infrastructure. Integration role is the bridge from sockets/packets/ND to FIB results and cached `dst_entry` objects; risks are subtle flag-driven refcount behavior (`RT6_LOOKUP_F_DST_NOREF`), VRF/l3mdev-aware source selection, and distinctions between FIB entries and cached `rt6_info`, so study call sites that choose strict lookups, cache storage, and exception aging.

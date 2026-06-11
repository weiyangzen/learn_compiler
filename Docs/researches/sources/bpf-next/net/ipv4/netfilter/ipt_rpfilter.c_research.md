# Research: sources/bpf-next/net/ipv4/netfilter/ipt_rpfilter.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/ipt_rpfilter.c`
- Purpose: IPv4 reverse-path-filter xtables match.
- Important symbols: `rpfilter_mt()` builds a reverse lookup `flowi4` from packet source/destination, mark, DSCP, and l3mdev, then calls `rpfilter_lookup_reverse()`; `rpfilter_lookup_reverse()` requires a unicast/local result and matching egress device unless loose mode is enabled; `rpfilter_check()` restricts use to `"raw"` or `"mangle"` tables and validates flags.
- Dependencies: FIB lookup (`fib_lookup`), nexthop-device check (`fib_info_nh_uses_dev`), xtables match ABI, routing scopes/types, l3mdev support.
- Integration role: firewall-time anti-spoofing primitive, mainly on PREROUTING.
- Risks: semantics depend on routing table state, marks, and VRF/l3mdev context; zero-net and loopback cases are explicitly special-cased and easy to overlook in policy review.
- Study notes: this is a routing-aware match, not just packet-header inspection.

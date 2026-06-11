# Research: sources/bpf-next/net/netfilter/xt_addrtype.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_addrtype.c`
- Purpose: `addrtype` match testing source/destination address type, with revision-1 interface-limited semantics and IPv6 support.
- Key symbols: IPv4 `match_type()`, IPv6 `match_lookup_rt6()/match_type6()`, `addrtype_mt_v0/v1()`, hook and flag validators.
- Dependencies: IPv4 `inet_dev_addr_type`, IPv6 route lookup and local/anycast checks, hook-dependent interface selection via `xt_in/xt_out`.
- Integration role: classification match for local/multicast/unicast/unreachable-like address categories.
- Risks/study notes: IPv6 feature set intentionally excludes some IPv4-only types (`BROADCAST`, `BLACKHOLE`, higher enum values); hook checks prevent invalid in/out interface limitation combinations.

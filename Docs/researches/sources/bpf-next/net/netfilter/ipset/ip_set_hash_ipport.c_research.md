# Research: sources/bpf-next/net/netfilter/ipset/ip_set_hash_ipport.c

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_ipport.c`
- Purpose: implements `hash:ip,port`, storing IP + transport port + protocol for IPv4/IPv6, with netmask/bitmask support added through the generic hash layer.
- Important symbols: `hash_ipport{4,6}_elem`; `IP_SET_HASH_WITH_NETMASK` and `IP_SET_HASH_WITH_BITMASK`; `hash_ipport{4,6}_{kadt,uadt}`; `hash_ipport_type` advertises revisions `0..7`, where rev 7 adds bitmask support.
- Dependencies: `ip_set_getport.h` supplies L4 extraction helpers; `ip_set_hash_gen.h` provides generated create/hash plumbing; userspace policies accept `NETMASK`, `BITMASK`, port ranges, timeout, counters/comments/skbinfo.
- Integration role: packet path extracts L3 + L4 tuple from skb and masks address with configured bitmask; userspace path validates proto, normalizes non-port protocols by zeroing `port`, and expands IPv4 by IP and/or port ranges, while IPv6 supports only port ranges.
- Risks: missing `PROTO` is fatal; protocols without ports still key on proto and zero port, so caller assumptions about port significance can be wrong; masked IPv4/IPv6 addresses that become all-zero are rejected.
- Study notes: retry state only stores `next.ip`/`next.port`, matching the nested iteration order; `IPPROTO_ICMP`/`IPPROTO_ICMPV6` are treated as special cases alongside true port-bearing protocols.

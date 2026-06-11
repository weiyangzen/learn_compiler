# Research: sources/bpf-next/net/netfilter/ipset/ip_set_hash_ipportnet.c

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_ipportnet.c`
- Purpose: implements `hash:ip,port,net`, where the third dimension is a network/prefix rather than a host, and supports `nomatch`.
- Important symbols: packed element fields `cidr:7` and `nomatch:1`; feature macros `IP_SET_HASH_WITH_NETS_PACKED`, `IP_SET_HASH_WITH_PROTO`, `IP_SET_HASH_WITH_NETS`; `hash_ipportnet{4,6}_do_data_match` returns negative match for `nomatch`.
- Dependencies: generic hash generation plus prefix helpers from `pfxlen.h`; netlink policies include `IP2_TO`, `CIDR2`, and `CADT_FLAGS`.
- Integration role: packet path derives default network prefix from generic set state (`h->nets[0].cidr[0]`), masks `ip2`, and tests/adds/deletes against generic hash code; userspace path can expand IPv4 across first-IP range, port range, and second-network range/CIDR decomposition.
- Risks: `nomatch` is encoded via flags shifted into upper bits, so correctness depends on generic flag handling; IPv4 range decomposition over `ip2` uses repeated `ip_set_range_to_cidr` and can explode combinatorially; IPv6 forbids address ranges except `PORT_TO`.
- Study notes: `CIDR2` is stored internally as `cidr - 1`; test operations invert `nomatch` semantics through `ip_set_enomatch`.

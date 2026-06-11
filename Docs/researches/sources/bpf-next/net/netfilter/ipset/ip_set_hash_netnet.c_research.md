# Research: sources/bpf-next/net/netfilter/ipset/ip_set_hash_netnet.c

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_netnet.c`
- Purpose: implements `hash:net,net`, a two-network tuple with optional `nomatch`, plus set-level `NETMASK`/`BITMASK` filtering.
- Important symbols: compact dual-address/dual-cidr element layouts (`ipcmp`, `ccmp`) for cheap equality; `IPSET_NET_COUNT 2`; `hash_netnet{4,6}_init`, `data_reset_elem`, `data_netmask(inner)`; revisions `0..4`.
- Dependencies: generic hash layer configured with `IP_SET_HASH_WITH_NETS`, `IP_SET_HASH_WITH_NETMASK`, and `IP_SET_HASH_WITH_BITMASK`; prefix helpers from `pfxlen.h`.
- Integration role: packet path reads two IP dimensions, applies per-dimension stored CIDR defaults plus global bitmask/netmask filtering, then dispatches to generated hash code; userspace path supports IPv4 range decomposition for both dimensions and exact/CIDR-based IPv6 inserts.
- Risks: IPv4 `IP_TO`/`IP2_TO` ranges can expand multiplicatively across both dimensions; bitmask application can turn a full-host IPv6 address into all-zero, which is explicitly rejected when `cidr[0] == HOST_MASK`; `nomatch` semantics again invert tests.
- Study notes: the “inner” boolean in `data_netmask` makes the generic code reusable for either dimension; `data_reset_elem` restores the second network while iterating the first.

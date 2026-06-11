# Research: sources/bpf-next/net/netfilter/ipset/ip_set_hash_net.c

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_net.c`
- Purpose: implements `hash:net`, keyed by network prefix, with `nomatch` support and IPv4 range-to-prefix decomposition.
- Important symbols: `hash_net{4,6}_elem` contains address, `cidr`, and `nomatch`; `IP_SET_HASH_WITH_NETS`; `hash_net{4,6}_do_data_match`, `data_netmask`, and `data_set/reset_flags`.
- Dependencies: `pfxlen.h` for prefix decomposition helpers and netmask tables; generic hash support from `ip_set_hash_gen.h`.
- Integration role: packet path derives default prefix length from generic set metadata and masks packet source/destination IP; userspace path supports exact network insert/test for IPv6 and exact/range insert for IPv4.
- Risks: all `/0` prefixes are rejected in this revision path for both families (`!e.cidr` invalid); `nomatch` flips semantics during testing; IPv4 range decomposition may create many CIDR blocks and hits `IPSET_MAX_RANGE`.
- Study notes: kernel test forces host-prefix matching (`/32` or `/128`) to probe stored network hierarchy; IPv4 retry stores only the next starting IP because CIDR is recomputed from remaining range.

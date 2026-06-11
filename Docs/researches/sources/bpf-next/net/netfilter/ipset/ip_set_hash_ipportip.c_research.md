# Research: sources/bpf-next/net/netfilter/ipset/ip_set_hash_ipportip.c

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_ipportip.c`
- Purpose: implements `hash:ip,port,ip`, keyed by source-like IP, protocol/port, and second IP dimension.
- Important symbols: `hash_ipportip{4,6}_elem`; `hash_ipportip{4,6}_{kadt,uadt}`; `hash_ipportip_type` with dimensions `IPSET_DIM_THREE` and features `IP`, `PORT`, `IP2`.
- Dependencies: packet parsing from `ip_set_getport.h`; generic hash machinery from `ip_set_hash_gen.h`; netlink policies admit `IP`, `IP2`, optional `IP_TO`/`CIDR`/`PORT_TO`, plus extension attributes.
- Integration role: packet path reads one IP from `DIM_ONE`, port/proto from `DIM_TWO`, and second IP from `DIM_THREE`; userspace path supports IPv4 expansion over first-IP and port ranges, but IPv6 only over port ranges.
- Risks: no mask/bitmask behavior here, so exact tuple matching only; missing or invalid proto aborts inserts; large Cartesian products of IPv4 range × port range are capped by `IPSET_MAX_RANGE`.
- Study notes: second IP is never range-expanded in this file; `data_next` only preserves state needed to resume outer dimensions.

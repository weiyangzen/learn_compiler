# Research: sources/bpf-next/net/netfilter/ipset/ip_set_hash_netport.c

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_netport.c`
- Purpose: implements `hash:net,port`, combining a network prefix with protocol/port and `nomatch`.
- Important symbols: packed `cidr:7` + `nomatch:1`; feature macros `IP_SET_HASH_WITH_PROTO`, `IP_SET_HASH_WITH_NETS`, `IP_SET_HASH_WITH_NETS_PACKED`; `hash_netport{4,6}_{kadt,uadt}`.
- Dependencies: `ip_set_getport.h` for transport parsing, `pfxlen.h` for range-to-CIDR, generic hash generator for the actual table mechanics.
- Integration role: kernel path uses the set’s default stored network prefix and packet L4 tuple; userspace path validates proto, normalizes non-port protocols, supports IPv4 IP and port range expansion, and IPv6 port-only expansion.
- Risks: internal `cidr` stores `prefix-1`, so off-by-one logic is pervasive; `PORT_TO` without a port-bearing protocol has no effect; test path uses `ip_set_enomatch`, so callers must understand negative-match entries.
- Study notes: IPv4 iteration first decomposes the address range into CIDRs, then iterates ports for each block; IPv6 path is much simpler because address ranges are unsupported.

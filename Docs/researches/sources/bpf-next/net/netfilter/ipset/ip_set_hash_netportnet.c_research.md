# Research: sources/bpf-next/net/netfilter/ipset/ip_set_hash_netportnet.c

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_netportnet.c`
- Purpose: implements `hash:net,port,net`, a three-dimensional key of outer network, port/proto, and inner network, with `nomatch`.
- Important symbols: dual-address/dual-cidr element with `port` and `proto`; `IPSET_NET_COUNT 2`, `IP_SET_HASH_WITH_NET0`, `hash_netportnet{4,6}_init`, and custom `hash_netportnet4_range_to_cidr` that preserves `/0`.
- Dependencies: generic hash layer plus `ip_set_getport.h` and prefix helpers; netlink policies allow `IP_TO`, `IP2_TO`, `PORT_TO`, `CIDR`, `CIDR2`, `PROTO`, `CADT_FLAGS`.
- Integration role: packet path reads first IP, L4 tuple, second IP, and masks both addresses using stored default CIDRs; userspace path supports large IPv4 cross-product expansion over outer net range, port range, and inner net range, while IPv6 supports only port-range variation.
- Risks: this file has the highest expansion complexity in the subset; `IPSET_MAX_RANGE` and resumable `h->next` state are critical to avoid unbounded work; `/0` support exists for IPv4 through the custom range helper and generic `NET0` mode.
- Study notes: equality uses combined `ipcmp` and `ccmp` to compare both networks cheaply; `data_reset_elem` exists because generic iteration mutates one dimension at a time.

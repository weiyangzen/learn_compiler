# Research: sources/bpf-next/net/netfilter/ipset/ip_set_hash_mac.c

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_mac.c`
- Purpose: implements `hash:mac`, a MAC-address keyed set with one dimension and optional timeout/counter/comment/skbinfo extensions.
- Important symbols: `hash_mac4_elem` stores `ETH_ALEN` bytes in a union padded for generic hashing; `hash_mac4_{kadt,uadt}`; `IP_SET_PROTO_UNDEF` tells the generator this type has no IP protocol semantics.
- Dependencies: Ethernet helpers from `etherdevice.h`, device type checks from `if_arp.h`/`if_ether.h`, generic hash generation via `ip_set_hash_gen.h`.
- Integration role: kernel path extracts source or destination MAC from the L2 header based on `IPSET_DIM_ONE_SRC`; userspace path accepts binary `IPSET_ATTR_ETHER`; module registers as `hash:mac` with revisions `0..1`.
- Risks: packet-path lookup fails unless skb has a valid Ethernet device/header; zero MAC addresses are rejected in both packet and userspace paths; despite `HOST_MASK` being set to 32 for generator compatibility, this type is not IP-based.
- Study notes: `data_next` is empty because no range retry semantics exist; create policy supports bucketsize/initval only at rev 1.

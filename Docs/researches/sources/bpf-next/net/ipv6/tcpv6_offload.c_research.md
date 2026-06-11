# Research: sources/bpf-next/net/ipv6/tcpv6_offload.c

Source group: `group-004083-b3e0085522be`
Grouped report: `Docs/researches/groups/group-004083-b3e0085522be_research.md`

## `sources/bpf-next/net/ipv6/tcpv6_offload.c`
- Purpose: TCPv6 GSO/GRO offload support, including fraglist-aware GRO and segmentation-time checksum repair.
- Important symbols: `tcp6_gro_receive()` validates pseudoheader checksum and feeds GRO; `tcp6_gro_complete()` finalizes checksum/GSO metadata; `tcp6_gso_segment()` handles segmentation for normal and fraglist skbs.
- Fraglist handling: `tcp6_check_fraglist_gro()` marks `NAPI_GRO_CB(skb)->is_flist` by consulting established-socket lookup when GRO fraglist is enabled; `__tcp6_gso_segment_list()` and `__tcpv6_gso_segment_list_csum()` repair per-segment TCP checksums if ports or IPv6 addresses differ across a list.
- Dependencies: generic TCP GRO/GSO helpers, IPv6 pseudoheader checksum helpers, inet6 established lookup, and `ip6_offload.h`.
- Integration role: `tcpv6_offload_init()` registers a `net_offload` entry for `IPPROTO_TCP` in the IPv6 offload table.
- Risks: assumes header pulls and encapsulation offsets are valid; fraglist paths are conditional on device features and can bypass normal pseudoheader recomputation; checksum fixups mutate headers across a segmented list in place.
- Study notes: the file is small and mechanical. Focus on the distinction between regular GSO and `SKB_GSO_FRAGLIST`, since that is where most IPv6-specific logic lives.

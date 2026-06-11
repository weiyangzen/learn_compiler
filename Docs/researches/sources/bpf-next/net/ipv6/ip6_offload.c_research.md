# Research: sources/bpf-next/net/ipv6/ip6_offload.c

Source group: `group-004078-eb50c7a0684b`
Grouped report: `Docs/researches/groups/group-004078-eb50c7a0684b_research.md`

## `sources/bpf-next/net/ipv6/ip6_offload.c`
- Purpose: IPv6 GSO/GRO implementation and registration, including extension-header-aware segmentation/aggregation and encapsulation helpers for IP-in-IP cases.
- Important symbols: `ipv6_gso_segment()`, `ipv6_gro_receive()`, `ipv6_gro_complete()`, `ipv6_gro_pull_exthdrs()`, `ipv6_exthdrs_len()`, offload descriptors `sit_offload`, `ip4ip6_offload`, `ip6ip6_offload`, and `ipv6_offload_init()`.
- Dependencies/config: depends on generic GSO/GRO APIs, per-protocol IPv6 offload tables `inet6_offloads[]`, TCPv6/UDPv6 offload implementations, and extension-header offload registration from `ipv6_exthdrs_offload_init()`.
- Integration role: registers the Ethernet IPv6 packet offload plus IPv4-in-IPv6 and IPv6-in-IPv6 protocol offloads, making segmentation and GRO work across native and encapsulated IPv6 traffic.
- Risks: extension-header walking must stay aligned with per-protocol offload flags; UDP fragmentation handling mutates fragment header offsets during segmentation; several paths return `ERR_PTR(-EINVAL/-EPROTONOSUPPORT)` if GSO type/protocol combinations do not line up.
- Study notes: the code distinguishes native versus encapsulated UDP fragmentation cases and preserves inner header state for encapsulation by setting `skb->encapsulation` and inner protocol/header pointers.

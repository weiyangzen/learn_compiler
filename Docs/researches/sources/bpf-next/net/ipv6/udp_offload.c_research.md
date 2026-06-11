# Research: sources/bpf-next/net/ipv6/udp_offload.c

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/ipv6/udp_offload.c`
IPv6 UDP GRO/GSO/UFO offload support. This file handles segmentation of outbound UDPv6 packets and aggregation/completion of inbound GRO flows.

Important symbols and configuration:
- `udp6_ufo_fragment` handles software UFO and UDP GSO segmentation, including fragment-header insertion for IPv6 fragmentation.
- `udp6_gro_receive` validates/normalizes checksum state, optionally looks up tunnel sockets, and defers to generic `udp_gro_receive`.
- `udp6_gro_complete` finalizes GRO packets and sets `SKB_GSO_FRAGLIST` / `SKB_GSO_UDP_L4` when fraglist aggregation is used.
- `udpv6_offload_init/exit` register/unregister `net_hotdata.udpv6_offload`.

Dependencies and integration role:
- Depends on IPv6 checksum helpers, generic GSO/GRO code, UDP segmentation helpers, and `__udp6_lib_lookup`.
- Ties UDPv6 into the IPv6 offload registry through `inet6_add_offload`.

Risks and study notes:
- `udp6_ufo_fragment` mutates header layout in-place; headroom and extension-header positioning are easy failure points.
- GRO path conditionally does socket lookup only when encapsulation support is enabled, so tunnel behavior spans this file and `udp.c`.
- Software UFO computes full UDP checksum before fragmentation; checksum/offload assumptions are central to correctness.

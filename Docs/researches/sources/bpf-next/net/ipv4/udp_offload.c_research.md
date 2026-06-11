# Research: sources/bpf-next/net/ipv4/udp_offload.c

Source group: `group-004075-cf2315678ed1`
Grouped report: `Docs/researches/groups/group-004075-cf2315678ed1_research.md`

## `sources/bpf-next/net/ipv4/udp_offload.c`
- Purpose and role: IPv4 UDP GSO/GRO/offload implementation, including UDP tunnel segmentation, GRO aggregation/completion, fraglist handling, and module registration as the UDP net offload backend.
- Important symbols and dependencies: `skb_udp_tunnel_segment()`, `__udp_gso_segment()`, `udp4_ufo_fragment()`, `udp_gro_receive()`, `udp4_gro_receive()`, `udp4_gro_complete()`, tunnel GRO static-call machinery, and dependencies on `net/gso.h`, `net/gro.h`, `udp_tunnel`, and offload tables.
- Risks and study notes: checksum adjustment logic is subtle across partial GSO, fraglists, encapsulation, and remcsum offload; tunnel GRO has dynamic dispatch with type refcounting and a static key; good entry points are `udp4_ufo_fragment()` for TX and `udp4_gro_receive()`/`udp_gro_complete()` for RX aggregation.

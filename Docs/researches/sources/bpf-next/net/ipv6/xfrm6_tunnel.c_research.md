# Research: sources/bpf-next/net/ipv6/xfrm6_tunnel.c

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/ipv6/xfrm6_tunnel.c`
IPv6 XFRM tunnel-type implementation plus per-net SPI allocation for IPv6 tunnel mode. It supports inbound tunnel receive, tunnel xfrm type registration, and lifecycle of SPI mappings keyed by address.

Important symbols and configuration:
- `struct xfrm6_tunnel_net` holds per-net hash tables for SPI-by-address and SPI-by-SPI.
- `xfrm6_tunnel_spi_lookup/alloc_spi` and helpers manage refcounted SPI assignment for source addresses.
- `xfrm6_tunnel_rcv` looks up SPI from source address and feeds `xfrm6_rcv_spi`.
- `xfrm6_tunnel_type` defines the IPv6 tunnel xfrm type; module init registers both the type and two tunnel handlers (`AF_INET6` and `AF_INET`).

Dependencies and integration role:
- Depends on generic xfrm type/tunnel registration, pernet subsystem support, IPv6 header parsing, and RCU/refcounted hash management.
- Complements the broader XFRM IPv6 stack by providing the tunnel-mode type-specific behavior.

Risks and study notes:
- SPI allocation is global per netns and protected by a single spinlock; lookup and free paths mix BH/RCU/refcount semantics.
- `xfrm6_tunnel_destroy` frees SPI association based on `x->props.saddr`; state/address lifecycle is therefore central to correctness.

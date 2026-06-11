# Research: sources/bpf-next/net/ipv6/ip6_checksum.c

Source group: `group-004078-eb50c7a0684b`
Grouped report: `Docs/researches/groups/group-004078-eb50c7a0684b_research.md`

## `sources/bpf-next/net/ipv6/ip6_checksum.c`
- Purpose: IPv6 checksum helpers, specifically pseudo-header checksum fallback and a utility to set UDPv6 checksums.
- Important symbols: `csum_ipv6_magic()` under `#ifndef _HAVE_ARCH_IPV6_CSUM`, and `udp6_set_csum()`.
- Dependencies/config: uses generic checksum primitives, UDP helpers, and `skb` checksum metadata (`CHECKSUM_PARTIAL`, `skb_is_gso()`, `lco_csum()`).
- Integration role: low-level shared utility for transports/tunnels needing IPv6 pseudo-header checksums or simple UDP tunnel checksum setup.
- Risks: `udp6_set_csum()` mutates skb checksum mode and offsets; callers must already have transport headers positioned correctly and pass the correct UDP payload length.
- Study notes: `nocheck` explicitly sets zero checksum even though normal IPv6 UDP requires a checksum; that exception is for specialized tunnel/simple cases handled by callers.

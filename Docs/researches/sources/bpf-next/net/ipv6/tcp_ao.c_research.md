# Research: sources/bpf-next/net/ipv6/tcp_ao.c

Source group: `group-004083-b3e0085522be`
Grouped report: `Docs/researches/groups/group-004083-b3e0085522be_research.md`

## `sources/bpf-next/net/ipv6/tcp_ao.c`
- Purpose: IPv6-specific helpers for TCP Authentication Option (TCP-AO, RFC5925), layered on top of generic AO infrastructure.
- Important symbols: `tcp_v6_ao_calc_key()` builds the RFC5925 KDF input block (`"TCP-AO"` label + IPv6 addresses/ports/ISNs) and derives a traffic key via `tcp_ao_calc_traffic_key()`.
- Entry points: `tcp_v6_ao_calc_key_*()` variants derive keys from skb/socket/request-sock context; `tcp_v6_ao_lookup()` and `_lookup_rsk()` resolve matching keys; `tcp_v6_ao_hash_pseudoheader()` and `tcp_v6_ao_hash_skb()` support MAC computation; `tcp_v6_parse_ao()` forwards setsockopt parsing to generic code.
- Dependencies: `tcp_sigpool`, generic AO lookup/hash helpers, IPv6 socket/request address fields, and l3 master ifindex lookup for scoped key matching.
- Integration role: this file is a thin AF_INET6 adapter consumed by the main TCPv6 stack, especially SYN-ACK hashing and established/request-sock key lookup.
- Risks: send/receive direction reverses address/port ordering and ISN placement, so misuse would silently compute the wrong key; `tcp_v6_ao_synack_hash()` allocates digest-sized temporary storage with `GFP_ATOMIC`.
- Study notes: this file is intentionally small. The key thing to verify when reading callers is which side’s addresses/ISNs are passed into each `_calc_key_*()` wrapper.

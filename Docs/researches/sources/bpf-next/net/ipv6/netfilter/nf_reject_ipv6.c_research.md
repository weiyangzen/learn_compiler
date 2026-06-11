# Research: sources/bpf-next/net/ipv6/netfilter/nf_reject_ipv6.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/netfilter/nf_reject_ipv6.c`
- Purpose: shared IPv6 reject/reset engine used by netfilter targets and nftables expressions.
- Important symbols/config: builders `nf_reject_skb_v6_tcp_reset()` and `nf_reject_skb_v6_unreach()` allocate reply skbs; send-side helpers are `nf_send_reset6()` and `nf_send_unreach6()`.
- Integration role: validates incoming IPv6/TCP/ICMPv6 structure, verifies checksums, constructs reply IPv6 and TCP/ICMPv6 headers, resolves routing, attaches conntrack state for TCP resets, and emits via `ip6_local_out()` or direct bridged transmit.
- Dependencies: IPv6 extension-header walking (`ipv6_skip_exthdr`), routing/XFRM lookup, bridge netfilter helpers, checksum helpers.
- Risks/study notes: many early exits are protocol-safety checks: no RST to RST, no ICMPv6 unreachable in response to ICMPv6 unreachable, and only unicast addresses for TCP reset generation. Bridged traffic has a separate transmit path to preserve expected Ethernet source MAC behavior.

# Research: sources/bpf-next/net/ipv6/ip6_icmp.c

Source group: `group-004078-eb50c7a0684b`
Grouped report: `Docs/researches/groups/group-004078-eb50c7a0684b_research.md`

## `sources/bpf-next/net/ipv6/ip6_icmp.c`
- Purpose: NAT-aware wrapper for sending ICMPv6 errors from ndo/tunnel contexts when conntrack NAT has rewritten the packet.
- Important symbols: `icmpv6_ndo_send()`.
- Dependencies/config: only built when both IPv6 and NF NAT are enabled; depends on conntrack/NAT state (`nf_ct_get()`, `IPS_NAT_MASK`) and falls back to plain `icmp6_send()`.
- Integration role: lets tunnel/offload code emit ICMPv6 errors using the pre-NAT source address expected by peers by temporarily rewriting `ipv6_hdr(skb_in)->saddr`.
- Risks: only adjusts source address, not broader packet context; clones shared skbs before mutation but silently drops to cleanup on malformed/non-writable packets.
- Study notes: this file is intentionally tiny; its value is preserving correct ICMP source behavior in NATed paths without forcing callers to understand conntrack internals.

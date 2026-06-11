# Research: sources/bpf-next/net/ipv4/ip_forward.c

Source group: `group-004065-7d98b028d420`
Grouped report: `Docs/researches/groups/group-004065-7d98b028d420_research.md`

## `sources/bpf-next/net/ipv4/ip_forward.c`
- Purpose: IPv4 forwarding fast path from routed ingress skb to forwarded egress skb.
- Important symbols: `ip_exceeds_mtu()` decides DF/PMTU failure with awareness of original-fragment size, `ignore_df`, and GSO validation; `ip_forward()` performs policy, TTL, route, strict-source-route, ICMP redirect, and netfilter forwarding logic; `ip_forward_finish()` finalizes options and sends via `dst_output()`.
- Dependencies and integration: consumes routing state from `skb_rtable()`, forwarding xfrm policy, netfilter `NF_INET_FORWARD`, ICMP error generation, and optional switchdev L3 offload marker handling.
- Control-flow details: TTL is checked before route-forward validation and decremented only after `skb_cow()` succeeds; PMTU failure emits `ICMP_FRAG_NEEDED`; router-alert packets may short-circuit into `ip_call_ra_chain()`.
- Risks: forwarding mutates packets in place, so the `skb_cow()` boundary is critical; strict-route and DF handling are correctness-sensitive; `sysctl_ip_fwd_update_priority` can rewrite skb priority from TOS.
- Study notes: this file is deliberately short because most policy and output work is delegated to routing, xfrm, netfilter, and option-processing helpers.

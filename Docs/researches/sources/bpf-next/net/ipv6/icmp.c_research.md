# Research: sources/bpf-next/net/ipv6/icmp.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/icmp.c`
- Purpose: core ICMPv6 receive, reply, and error-generation implementation, including rate limiting, echo handling, notifier delivery, and sysctl exposure.
- Important symbols: per-CPU control sockets `ipv6_icmp_sk`; outbound path via `icmp6_send()` and `icmpv6_push_pending_frames()`; inbound dispatch via `icmpv6_rcv()`; error delivery via `icmpv6_notify()`; echo replies via `icmpv6_echo_reply()`; RFC4884-style extension support via `icmp6_ext_*`; sysctl table template at the end.
- Dependencies: IPv6 routing, XFRM policy checks, raw/ping sockets, ND/MLD/SEG6 handlers, error queue and flow helpers, ICMP global/per-host rate limiting, optional MIP6 address swapping.
- Integration role: central IPv6 control-plane endpoint registered as `inet6_protocol` for `IPPROTO_ICMPV6`, and the stack-wide helper for sending ICMPv6 errors from other modules.
- Risks: many policy gates interact: multicast/anycast rules, “no errors in response to errors”, route/XFRM lookup, and rate limiting; extension-object generation clones and rewrites skb content; reply source-address choice depends on routing, scope, and sysctls.
- Study notes: read `icmp6_send()` slowly; it is the policy-heavy heart of the file. Then map how `icmpv6_rcv()` categorizes message types and hands them to protocol-specific subsystems.

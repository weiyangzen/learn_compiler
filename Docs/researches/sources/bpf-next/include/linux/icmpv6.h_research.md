# Research: sources/bpf-next/include/linux/icmpv6.h

Source group: `group-003763-48fbf606ec7d`
Grouped report: `Docs/researches/groups/group-003763-48fbf606ec7d_research.md`

## `sources/bpf-next/include/linux/icmpv6.h`
- Purpose: internal ICMPv6 helper/API header, including send helpers and error classification.
- Important symbols/config: `icmp6_hdr()`, `icmpv6_send()`, `icmpv6_ndo_send()`, `icmpv6_flow_init()`, `icmpv6_param_prob()`, `icmpv6_is_err()`, plus init/cleanup/error-convert declarations.
- Dependencies: IPv6 skb metadata (`IP6CB` / `inet6_skb_parm`), `struct sk_buff`, `struct in6_addr`, `struct flowi6`, and compile-time `CONFIG_IPV6` / `CONFIG_NF_NAT`.
- Integration role: provides the common API surface that IPv6 stack code and some netdevice/NAT paths use to generate ICMPv6 control traffic.
- Risks: most helpers compile to no-ops when IPv6 is disabled, so feature code must tolerate silent stubs. Like IPv4, header access assumes transport-header correctness.
- Study notes: the `ndo_send` split shows a NAT-aware path vs. a fallback local parameter block; error classification is intentionally limited to destination-unreachable/too-big/time-exceeded/param-problem.

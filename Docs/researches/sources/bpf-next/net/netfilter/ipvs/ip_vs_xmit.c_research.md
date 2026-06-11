# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_xmit.c

Source group: `group-004107-542d3fa1039b`
Grouped report: `Docs/researches/groups/group-004107-542d3fa1039b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_xmit.c`
- Purpose: IPVS egress datapath for IPv4/IPv6 forwarding modes: null/local accept, bypass, NAT, direct routing, tunnel, and ICMP-specific handling. It owns route lookup, TTL/hop-limit decrement, PMTU/fragmentation checks, skb rewrites, and final handoff to `NF_HOOK`, `ip_local_out`, or `ip6_local_out`.
- Important symbols/configuration: `IP_VS_RT_MODE_*` controls local/non-local/rdr/connect/known-next-hop/tunnel routing policy; route cache lives in `ip_vs_dest->dest_dst` via `__ip_vs_dst_set/__ip_vs_dst_check`; tunnel helpers are `ip_vs_prepare_tunneled_skb`, `ipvs_gue_encap`, `ipvs_gre_encap`; IPv6 paths are guarded by `CONFIG_IP_VS_IPV6`; tunnel MTU logic depends on `dest->tun_type`, `tun_flags`, and PMTU sysctl.
- Dependencies/integration/risk/study notes: tightly coupled to skb routing APIs, conntrack/IPVS helpers, ICMP error generation, and GSO/tunnel offload handling. Main risks are subtle skb ownership/refcount rules (`skb_dst_set_noref` vs refcounted dst), local/non-local route boundary mistakes, PMTU underflow after tunnel overhead subtraction, and NAT-to-loopback/conntrack clash corner cases. Study route acquisition (`__ip_vs_get_out_rt*`) first, then each transmitter’s rewrite/send path.

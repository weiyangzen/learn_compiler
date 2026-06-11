# Research: sources/bpf-next/net/ipv6/xfrm6_output.c

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/ipv6/xfrm6_output.c`
IPv6 XFRM/IPsec transmit-side wrapper. It decides whether packets require fragmentation before XFRM output and routes packets through post-routing netfilter when applicable.

Important symbols and configuration:
- `xfrm6_local_rxpmtu` and `xfrm6_local_error` report PMTU/EMSGSIZE events back to the socket.
- `xfrm6_noneed_fragment` exempts already-fragmented ESP/AH traffic from additional fragmentation handling.
- `__xfrm6_output` performs MTU checks, tunnel-mode fragmentation policy, and dispatches to `xfrm_output`.
- `xfrm6_output` wraps the path in `NF_HOOK_COND(NF_INET_POST_ROUTING)`.

Dependencies and integration role:
- Depends on dst/xfrm state, IPv6 fragmentation (`ip6_fragment`), route MTU queries, and netfilter.
- Serves as the IPv6-family `output` callback later registered in `xfrm6_state.c`.

Risks and study notes:
- Fragmentation policy changes based on tunnel mode, GSO state, `ignore_df`, and xfrm-local-dontfrag behavior.
- The distinction between `xfrm6_local_rxpmtu` and generic `xfrm_local_error` is socket-facing and easy to miss in PMTU debugging.

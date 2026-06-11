# Research: sources/bpf-next/net/ipv6/netfilter.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter.c`
Purpose: IPv6-specific netfilter core helpers for rerouting and bridge fragmentation.

Important symbols/configuration: `ip6_route_me_harder` recomputes routing/xfrm for modified packets; `__nf_ip6_route` performs route lookup with optional strict interface semantics; `br_ip6_fragment` fragments bridged IPv6 packets, using either frag-list fast path or generic fragment generation.

Dependencies: IPv6 routing (`ip6_route_output`, `ip6_route_lookup`), XFRM, bridge internals (`BR_INPUT_SKB_CB`), defragmentation/fragmentation helpers, headroom expansion, and `nf_bridge_frag_data`.

Integration role: used by netfilter targets or bridge code after packet mangling/duplication/NAT-like operations that invalidate the existing route or require refragmentation before output.

Risks: sensitive to skb geometry, headroom, checksum state, and bridge metadata; `br_ip6_fragment` blackholes on many invalid MTU/header combinations by freeing skb and returning success-like `0`, which callers need to understand; reroute path must keep XFRM/session decoding aligned with any header edits.

Study notes: `ip6_route_me_harder` is the key post-mangle reroute hook; `br_ip6_fragment` is mostly transport plumbing around IPv6 fragment helpers.

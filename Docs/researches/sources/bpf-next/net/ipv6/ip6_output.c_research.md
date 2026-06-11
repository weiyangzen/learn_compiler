# Research: sources/bpf-next/net/ipv6/ip6_output.c

Source group: `group-004079-38d75cfefc6e`
Grouped report: `Docs/researches/groups/group-004079-38d75cfefc6e_research.md`

## `sources/bpf-next/net/ipv6/ip6_output.c`
- Purpose: core IPv6 transmit/forward path. This file covers local output (`ip6_output`, `ip6_xmit`), forwarding (`ip6_forward`), fragmentation (`ip6_fragment` and helpers), route cache validation/lookup, and corked datagram assembly (`ip6_append_data`, `ip6_make_skb`).
- Important symbols:
  - `ip6_finish_output2` resolves neighbour/L2 delivery, handles multicast loopback and link-layer headroom growth.
  - `__ip6_finish_output` / `ip6_finish_output` enforce XFRM reroute handling, GSO checks, fragmentation, and cgroup BPF egress verdicts.
  - `ip6_xmit` constructs the IPv6 header from `flowi6`/socket state and enters `NF_INET_LOCAL_OUT`.
  - `ip6_forward` is the router fast path with policy checks, hop-limit decrement, redirect generation, proxy NDP handling, and PMTU checks.
  - Fragmentation is split between frag-list fast path (`ip6_fraglist_*`) and copy-based slow path (`ip6_frag_*`, `ip6_fragment`).
  - Corking/sendmsg path is `ip6_setup_cork` + `__ip6_append_data` + `__ip6_make_skb`; this is where GSO, zerocopy, splice-pages, checksumming, and extension headers are assembled.
- Dependencies/integration:
  - Heavy coupling to netfilter (`NF_HOOK*`), XFRM, BPF cgroup egress, neighbour discovery, lwtunnel, l3mdev, GSO, route lookup (`ip6_route_output*`), and socket dst caching.
  - Multicast routing hooks into `mroute6_is_socket`; local output can be redirected through `ip6_mr_output` elsewhere.
- Risks:
  - Many MTU/header-length invariants; first-fragment header-chain constraints (RFC 7112) and “no atomic fragment” handling are easy regression points.
  - Mixed RCU, skb ownership, frag-list geometry, and zerocopy accounting make memory-lifetime bugs plausible.
  - Forwarding path has security-critical source-address validation and policy checks; changes here can alter router behavior.
- Study notes: read this in layers: `ip6_output`/`ip6_xmit` first, then `ip6_forward`, then fragmentation, then corking. The corking path is the densest part and explains most datagram send complexity.

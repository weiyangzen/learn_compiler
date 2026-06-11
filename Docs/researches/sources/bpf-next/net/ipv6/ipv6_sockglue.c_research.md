# Research: sources/bpf-next/net/ipv6/ipv6_sockglue.c

Source group: `group-004079-38d75cfefc6e`
Grouped report: `Docs/researches/groups/group-004079-38d75cfefc6e_research.md`

## `sources/bpf-next/net/ipv6/ipv6_sockglue.c`
- Purpose: IPv6 socket option glue layer. This file is the main `setsockopt`/`getsockopt` dispatcher for `SOL_IPV6`, plus router-alert subscription management and sticky extension-header option handling.
- Important symbols:
  - `ip6_ra_control` maintains the global router-alert raw-socket chain protected by `ip6_ra_lock`.
  - `ipv6_update_options` swaps sticky tx options and updates TCP MSS/ext-header accounting.
  - Multicast membership/filter helpers: `do_ipv6_mcast_group_source`, `ipv6_set_mcast_msfilter`, `ipv6_mcast_join_leave`, and compat variants.
  - `ipv6_set_opt_hdr` validates/stores sticky hop-by-hop/routing/destination headers; SRH validation is explicit for routing header type 4.
  - `do_ipv6_setsockopt` handles most socket state mutation, including `IPV6_ADDRFORM`, v6-only, PMTU mode, flowlabel, pktinfo, multicast iface, transparent/freebind, receive ancillary toggles, mroute delegation, and XFRM policy sockopts.
  - `do_ipv6_getsockopt` mirrors that state out and reconstructs 2292 packet options from `np->pktoptions` or sticky state.
- Dependencies/integration:
  - Touches TCP/UDP behavior, dst cache reset, IPv6 multicast/anycast membership APIs, mroute socket options, xfrm policy, netfilter fallback sockopts, Segment Routing validation (`seg6_validate_srh`), and compat syscall translation.
- Risks:
  - `IPV6_ADDRFORM` mutates a live connected IPv6 TCP/UDP socket into IPv4 state; this is heavily constrained and easy to misunderstand.
  - Some options are lockless, others require `sockopt_lock_sock`; state transitions intentionally mix atomic/RCU paths.
  - Sticky extension-header updates must maintain memory accounting and option validation.
- Study notes: divide the file into three concerns: router-alert/sticky option helpers, `setsockopt`, and `getsockopt`. The many `rxopt.bits` toggles are mostly ancillary-data plumbing; the more delicate paths are `IPV6_ADDRFORM`, option-header updates, and multicast source filtering.

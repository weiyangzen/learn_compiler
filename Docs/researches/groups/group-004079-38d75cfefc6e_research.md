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

## `sources/bpf-next/net/ipv6/ip6_tunnel.c`
- Purpose: generic IPv6 tunnel netdevice implementation (`ip6tnl`), supporting IPv6-in-IPv6, IPv4-in-IPv6, and optionally MPLS-in-IPv6, with both configured endpoints and metadata mode.
- Important symbols:
  - Per-net registry is `struct ip6_tnl_net`; lookup/link/unlink live in `ip6_tnl_lookup`, `ip6_tnl_bucket`, `ip6_tnl_link`, `ip6_tnl_unlink`.
  - Rx path: `ipxip6_rcv` finds the tunnel, applies XFRM/policy and address checks, pulls the outer header, optionally builds metadata dst, then `__ip6_tnl_rcv` decapsulates and hands to GRO.
  - Tx path: `ip6_tnl_xmit` does route lookup/cache use, PMTU enforcement, headroom expansion, encapsulation, optional encap-limit TLV insertion, and final `ip6tunnel_xmit`.
  - `ipxip6_tnl_xmit` derives outer flow/DSCP/ECN policy from tunnel parameters or metadata and maps ICMP/PTB errors back to the inner protocol.
  - Control plane: ioctl path (`ip6_tnl_siocdevprivate`) and rtnetlink path (`ip6_tnl_newlink`, `ip6_tnl_changelink`, `ip6_tnl_fill_info`).
- Dependencies/integration:
  - Depends on XFRM tunnel registration, rtnl link ops, per-net setup, dst cache, GRO cells, netlink tunnel attrs, DSCP/ECN helpers, and shared tunnel helpers in `net/ip_tunnels.h`.
  - Supports encapsulation plugins via `ip6_tnl_encap_add_ops` / `ip6_tnl_encap_setup`.
- Risks:
  - Tunnel selection precedence is nontrivial: exact match, wildcard local/remote, collect-metadata, then fallback device.
  - PMTU/headroom math includes L2 type, outer IPv6, encap headers, tunnel headers, and optional encap-limit TLV; mistakes can surface as hard-to-debug drops.
  - Metadata mode and cache mode are intentionally different; mixing them incorrectly would break route or encapsulation semantics.
- Study notes: the clean split is registry/control-plane, decap path, then encap path. Follow `ip6_tnl_link_config` to see how parameters become device flags/MTU/flow template.

## `sources/bpf-next/net/ipv6/ip6_udp_tunnel.c`
- Purpose: small IPv6 UDP-tunnel support helpers for creating kernel UDP6 sockets, building outer UDP+IPv6 headers, and performing IPv6 route lookup for UDP-based tunnels.
- Important symbols:
  - `udp_sock_create6` creates/binds/connects an IPv6 UDP socket and applies v6-only, bind-to-device, and checksum policy from `udp_port_cfg`.
  - `udp_tunnel6_xmit_skb` prepends UDP and IPv6 headers, computes UDPv6 checksum via `udp6_set_csum`, then transmits with `ip6tunnel_xmit`.
  - `udp_tunnel6_dst_lookup` builds a `flowi6` from tunnel key + UDP ports + DS field, consults optional dst cache, and resolves the route through `ip6_dst_lookup_flow`.
- Dependencies/integration:
  - Uses shared UDP tunnel abstractions (`udp_port_cfg`, `ip_tunnel_key`, `dst_cache`) and IPv6 routing/output helpers from the broader tunnel stack.
- Risks:
  - Route loop check is explicit (`dst_dev(dst) == dev`); callers must handle `-ELOOP`.
  - Checksum behavior is caller-configurable and easy to misuse if peer expectations differ.
- Study notes: this file is a support layer, not a full device implementation; its semantics are mostly determined by its callers in higher-level UDP tunnel drivers.

## `sources/bpf-next/net/ipv6/ip6_vti.c`
- Purpose: IPv6 VTI (`vti6`) device implementation for policy/IPsec tunneling. Unlike generic `ip6tnl`, transmit/receive is tightly coupled to XFRM state lookup and mark/key-based policy selection.
- Important symbols:
  - Per-net registry mirrors `ip6tnl`: `struct vti6_net`, `vti6_tnl_lookup`, `vti6_tnl_link`, `vti6_locate`.
  - Rx path: `vti6_input_proto` locates the tunnel, validates tunnel proto/policy, stores the tunnel in `XFRM_TUNNEL_SKB_CB`, and enters `xfrm_input`; `vti6_rcv_cb` finishes by enforcing inbound policy with the tunnel input key as mark and accounting to the device.
  - Tx path: `vti6_tnl_xmit` decodes session flow, overwrites `flowi_mark` with tunnel output key, then `vti6_xmit` performs route/XFRM lookup and sends via `dst_output`.
  - Error handling is IPsec-aware: `vti6_err` parses ESP/AH/IPComp SPI and updates PMTU or redirects the matching XFRM state.
  - Netlink/ioctl management uses VTI-specific parameter structs with inbound/outbound keys.
- Dependencies/integration:
  - Deeply integrated with XFRM protocols/tunnels (`ESP`, `AH`, `COMP`, optionally IPv6 xfrm tunnel receive handlers), `ip6_tnl_rcv_ctl` / `ip6_tnl_xmit_ctl`, and tunnel netdevice plumbing.
- Risks:
  - Correct behavior depends on mark/key propagation and XFRM state matching; a wrong mark or wrong family/mode check can silently blackhole traffic.
  - MTU handling is delegated to post-XFRM route state; PTB generation differs for IPv4 vs IPv6 inner packets.
- Study notes: compare this file against `ip6_tunnel.c`; the control-plane shape is similar, but the datapath is XFRM-first rather than generic encapsulation-first.

## `sources/bpf-next/net/ipv6/ip6mr.c`
- Purpose: IPv6 multicast routing subsystem: multicast routing tables, VIF management, MFC cache management, unresolved-cache queueing, PIM register support, netlink/proc introspection, and socket/ioctl control plane.
- Important symbols:
  - Table/rules: `ip6mr_new_table`, `ip6mr_rules_init`, `ip6mr_fib_lookup`, and the `mr_table_ops` setup determine single-table vs multi-table behavior.
  - Cache management: `ip6mr_cache_find*`, `ip6mr_cache_alloc*`, `ip6mr_mfc_add`, `ip6mr_mfc_delete`, `ip6mr_cache_unresolved`, `ip6mr_cache_resolve`.
  - Timed unresolved handling uses `mfc_unres_lock`, `ipmr_do_expire_process`, and `ipmr_expire_process`.
  - Forwarding datapath is `ip6_mr_input` / `ip6_mr_output` with `ip6_mr_forward`, `ip6_mr_output_finish`, `ip6mr_prepare_xmit`, `ip6mr_forward2`, `ip6mr_output2`.
  - VIF management is `mif6_add` / `mif6_delete`; PIM register device support is behind `CONFIG_IPV6_PIMSM_V2`.
  - User interfaces span raw-socket sockopts (`ip6_mroute_setsockopt`/`getsockopt`), ioctl/compat ioctl, rtnetlink route get/dump, and `/proc/ip6_mr_*`.
- Dependencies/integration:
  - Builds on generic multicast-routing helpers (`mr_table`, `mr_mfc`, notifier helpers), fib rules, rtnetlink, procfs, raw ICMPv6 control sockets, and the IPv6 output path.
  - Visible forwarding hook back into normal transmission is `ip6_output`.
- Risks:
  - Locking is layered: `mrt_lock` for table/vif/cache state, `mfc_unres_lock` for unresolved queue, plus RCU for datapath reads. Changes here can easily introduce races.
  - Cache semantics distinguish resolved `(S,G)`, wildcard `(*,G)`/`(*,*)`, and unresolved entries; forwarding behavior changes materially between them.
  - PIM register handling rewrites packet layout and depends on checksum/length validation.
- Study notes: start with table/VIF/cache data structures, then read unresolved-cache flow, then the forwarding logic. The forwarding code is easier once `mfc_parent`, TTL thresholds, and VIF indices are understood.

## `sources/bpf-next/net/ipv6/ipcomp6.c`
- Purpose: IPv6 IPComp XFRM support per RFC 3173, including state initialization, tunnel-association state creation, protocol registration, and ICMPv6 error handling for compressed traffic.
- Important symbols:
  - `ipcomp6_init_state` validates mode, sets header overhead, invokes generic `ipcomp_init_state`, and for tunnel mode attaches an auxiliary IPv6 tunnel state.
  - `ipcomp6_tunnel_create` / `ipcomp6_tunnel_attach` allocate or look up the associated IPv6 tunnel XFRM state and maintain `tunnel_users`.
  - `ipcomp6_err` maps ICMPv6 PTB/redirect back to the correct XFRM state using the CPI-derived SPI.
  - Registered objects are `ipcomp6_type` and `ipcomp6_protocol`.
- Dependencies/integration:
  - Thin wrapper over generic XFRM/IPComp code (`ipcomp_input`, `ipcomp_output`, `ipcomp_destroy`, `ipcomp_init_state`) plus IPv6 tunnel SPI allocation and PMTU/redirect helpers.
- Risks:
  - Tunnel attachment is stateful and reference-counted; failure paths explicitly mark state dead and release it.
  - Only transport and tunnel modes are accepted; unsupported mode handling is intentional and enforced with extack text.
- Study notes: most logic is control-plane/XFRM registration glue. The actual compression/decompression work is delegated to generic IPComp helpers, not implemented here.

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

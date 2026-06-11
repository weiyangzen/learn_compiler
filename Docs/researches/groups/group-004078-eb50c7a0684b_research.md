## `sources/bpf-next/net/ipv6/ila/ila_xlat.c`
- Purpose: per-netns ILA translation map for IPv6 destination locator rewriting, with control-plane management over generic netlink and data-plane activation via an IPv6 prerouting netfilter hook.
- Important symbols: `struct ila_xlat_params`, `struct ila_map`, `rht_params`, `ila_add_mapping()`, `ila_del_mapping()`, `ila_xlat_addr()`, `ila_xlat_nl_*`. The rhashtable key is `xp.ip.locator_match`; collisions/same-key variants are handled by an RCU sublist ordered by `ila_order()` so interface-specific mappings outrank wildcard ones.
- Dependencies/config: relies on `ila.h` helpers such as `ila_init_saved_csum()`, `ila_update_ipv6_locator()`, `ila_a2i()`, plus netfilter, generic netlink, RCU, and per-net state `ila_net_id`. Hook registration is lazy: `nf_register_net_hooks()` happens only when the first mapping is added.
- Integration role: netlink commands add/delete/query/flush mappings; `ila_nf_input()` invokes translation during `NF_INET_PRE_ROUTING`; per-net init/exit allocate hash locks, init/destroy the rhashtable, and unregister hooks before teardown.
- Risks: `parse_nl_config()` does not enforce required attributes here; `ila_xlat_nl_cmd_del_mapping()` drops the delete error and always returns `0`; matching only distinguishes `ifindex`, so other policy dimensions are absent in this file; `ila_xlat_addr()` assumes `skb->dev` and a valid pulled IPv6 header.
- Study notes: the key design is “rhashtable head + RCU side list” to support exact-key lookup with additional wildcard precedence; dump logic tracks `skip` inside a hash bucket chain to resume correctly after partial netlink dumps.

## `sources/bpf-next/net/ipv6/inet6_connection_sock.c`
- Purpose: IPv6 routing and transmit helpers for connection-oriented sockets, mainly request sockets and established `inet_connection_sock` users.
- Important symbols: `inet6_csk_route_req()`, `inet6_csk_route_socket()`, `inet6_csk_xmit()`. These populate `flowi6`, run `fl6_update_dst()` against IPv6 tx options, resolve routes with `ip6_dst_lookup_flow()`, and cache/store dst entries.
- Dependencies/config: depends on IPv6 socket state (`ipv6_pinfo`), request socket state (`inet_request_sock`), security classifiers, ECN helpers, and `ip6_xmit()`.
- Integration role: common lower-layer utility used by TCPv6-style protocols to route SYN-ACK/request traffic and send data while reusing cached dst state via `__sk_dst_check()`/`np->dst_cookie`.
- Risks: soft errors are only recorded on route failure in `inet6_csk_xmit()`; caller must respect returned `NULL`/`ERR_PTR`; `fl6->daddr` is temporarily rewritten during route resolution and explicitly restored.
- Study notes: this file is very small but sits on the hot path; most policy and routing semantics live in shared IPv6 routing helpers rather than here.

## `sources/bpf-next/net/ipv6/inet6_hashtables.c`
- Purpose: IPv6 transport hashing, established/listener lookup, reuseport selection, and ephemeral-port connect hashing.
- Important symbols: `inet6_init_ehash_secret()`, `inet6_ehashfn()`, `__inet6_lookup_established()`, `inet6_lookup_listener()`, `inet6_lookup_reuseport()`, `inet6_hash_connect()`, `__inet6_check_established()`.
- Dependencies/config: uses per-net TCP hashinfo, jhash mixing with `tcp_ipv6_hash_secret`, BPF socket lookup (`bpf_sk_lookup_run_v6`), reuseport infrastructure, l3mdev awareness, and timewait handling.
- Integration role: core lookup engine for TCP/UDP IPv6 demux and for bind/connect collision checks. Listener lookup first consults BPF redirection, then exact-address lhash2, then `in6addr_any`.
- Risks: correctness depends on RCU/refcount retry patterns in `__inet6_lookup_established()`; `compute_score()` only considers exact bound-address match and bound device, so higher-level wildcard behavior lives elsewhere; ephemeral port offset relies on secure hash state being initialized.
- Study notes: `inet6_ehashfn()` intentionally adds `lport` after hashing rather than fully mixing it, matching the comment’s historical compatibility note.

## `sources/bpf-next/net/ipv6/ioam6.c`
- Purpose: IPv6 IOAM control plane and trace data filling: manages IOAM namespaces and schemas, exposes them via generic netlink, emits IOAM events, and fills trace option data in packets.
- Important symbols: rhashtables `namespaces`/`schemas`, genl ops `ioam6_genl_addns/delns/addsc/delsc/ns_set_schema`, `ioam6_event()`, `ioam6_trace_compute_nodelen()`, `ioam6_fill_trace_data()`.
- Dependencies/config: uses per-net storage `ioam6_pernet_data`, generic netlink family `ioam6_genl_family`, optional `CONFIG_IPV6_IOAM6_LWTUNNEL`, qdisc stats, device IPv6 config IDs, and RCU for namespace<->schema associations.
- Integration role: this is the shared IOAM6 state manager. Tunnel/forwarding code can query `ioam6_namespace()` and call `ioam6_fill_trace_data()` to append live node metadata into a preallocated trace block.
- Risks: namespace/schema association is single-reference in each direction, so rebinding one side can silently detach another; many trace fields are stubbed as unavailable; `__ioam6_fill_trace_data()` assumes `skb_dst_dev_rcu(skb)` is non-NULL.
- Study notes: bit-based trace filling is explicit and easy to map to IOAM trace-type bits; opaque snapshot support (`bit22`) prepends schema header and optional schema payload, but `nodelen` intentionally excludes that extra schema area.

## `sources/bpf-next/net/ipv6/ioam6_iptunnel.c`
- Purpose: lightweight tunnel (`lwtunnel`) implementation for inserting IPv6 IOAM hop-by-hop options inline or via IPv6 encapsulation.
- Important symbols: `struct ioam6_lwt`, `struct ioam6_lwt_encap`, `ioam6_build_state()`, `ioam6_output()`, `ioam6_do_inline()`, `ioam6_do_encap()`, `ioam6_encap_cmp()`, `ioam6_iptun_ops`.
- Dependencies/config: depends on lwtunnel infrastructure, dst cache, IPv6 route lookup, `ioam6_namespace()`/`ioam6_fill_trace_data()`, and netlink attribute policy `ioam6_iptunnel_policy`.
- Integration role: parses route encap attributes into persistent tunnel state, injects IOAM hop-by-hop data at output time, optionally rate-limited by `k over n` frequency counters, and caches transformed-route destinations.
- Risks: trace validation rejects several bits but mostly trusts caller-provided header layout; `atomic_fetch_inc(&pkt_cnt)` drives frequency selection without wrap mitigation beyond modulo behavior; the fake `null_dst` trick is subtle and required to avoid dst-cache reference loops when transformation keeps the same destination.
- Study notes: mode `AUTO` chooses inline for local packets (`!skb->dev`) and encapsulation for transit packets; `cmp_encap()` only compares namespace ID from the trace header, not the full trace header contents.

## `sources/bpf-next/net/ipv6/ip6_checksum.c`
- Purpose: IPv6 checksum helpers, specifically pseudo-header checksum fallback and a utility to set UDPv6 checksums.
- Important symbols: `csum_ipv6_magic()` under `#ifndef _HAVE_ARCH_IPV6_CSUM`, and `udp6_set_csum()`.
- Dependencies/config: uses generic checksum primitives, UDP helpers, and `skb` checksum metadata (`CHECKSUM_PARTIAL`, `skb_is_gso()`, `lco_csum()`).
- Integration role: low-level shared utility for transports/tunnels needing IPv6 pseudo-header checksums or simple UDP tunnel checksum setup.
- Risks: `udp6_set_csum()` mutates skb checksum mode and offsets; callers must already have transport headers positioned correctly and pass the correct UDP payload length.
- Study notes: `nocheck` explicitly sets zero checksum even though normal IPv6 UDP requires a checksum; that exception is for specialized tunnel/simple cases handled by callers.

## `sources/bpf-next/net/ipv6/ip6_fib.c`
- Purpose: main IPv6 FIB/radix-tree implementation: table lifecycle, route insert/delete/replace, lookup scaffolding, walkers/dumps, notifier fanout, GC, and `/proc` iteration.
- Important symbols: `fib6_info_alloc()/destroy_rcu()`, `fib6_new_table()/fib6_get_table()`, `fib6_add()`, `fib6_del()`, `fib6_add_1()`, `fib6_add_rt2node()`, `fib6_repair_tree()`, `fib6_walk*()`, `fib6_run_gc()`, `inet6_dump_fib()`.
- Dependencies/config: heavily tied to per-net IPv6 state, RCU, rtnetlink, notifier chains, nexthop API, subtree support via `CONFIG_IPV6_SUBTREES`, multiple tables via `CONFIG_IPV6_MULTIPLE_TABLES`, and procfs/BPF iterators.
- Integration role: this is the core IPv6 routing database implementation underlying lookups, netlink route management, notifications, exception aging, and route dumps.
- Risks: very high mutation complexity around RCU pointers, walker state repair, multipath sibling accounting, and intermediate-node cleanup; replacement/add semantics depend on netlink flag combinations and are easy to misread; purge paths must release cached per-cpu routes and exception tables before freeing routes.
- Study notes: the tree stores route lists per node ordered by metric, with ECMP sibling linkage across equal-metric routes; serial numbers (`fn_sernum`) are used to invalidate cached traversals/dumps after tree mutation.

## `sources/bpf-next/net/ipv6/ip6_flowlabel.c`
- Purpose: global IPv6 flow-label manager handling allocation, sharing policy, socket attachment, renewal/GC, and procfs visibility.
- Important symbols: global hash `fl_ht`, `fl_lookup()/fl_intern()`, `fl_create()`, `fl6_renew()`, `ipv6_flowlabel_get()/put()/renew()/opt()`, `fl6_merge_options()`, GC timer `ip6_fl_gc_timer`.
- Dependencies/config: uses per-net filtering only at lookup/purge time, socket-side linked lists under `ip6_sk_fl_lock`, RCU, procfs, and static key `ipv6_flowlabel_exclusive` for costly exclusive/optioned labels.
- Integration role: mediates `IPV6_FLOWLABEL_MGR`-style socket options, keeps flow-label ownership/share rules, and merges stored tx options with per-send options.
- Risks: flow labels are stored in a global table shared across netns with netns checks in traversal, so lifecycle reasoning spans global and per-net state; concurrency uses separate global and per-socket locks plus RCU; memory admission policy in `mem_check()` is heuristic and privilege-sensitive.
- Study notes: share modes materially affect ownership checks (`ANY`, `EXCL`, `PROCESS`, `USER`); exclusive or option-carrying labels toggle a static branch so the fast path can skip extra checks when unused.

## `sources/bpf-next/net/ipv6/ip6_gre.c`
- Purpose: GRE over IPv6 driver, including plain `ip6gre`, `ip6gretap`, and `ip6erspan` devices, RX demux, TX encapsulation, tunnel lookup tables, netlink/rtnl setup, and collect-metadata support.
- Important symbols: `struct ip6gre_net`, tunnel hash tables `tunnels[4][...]`, `ip6gre_tunnel_lookup()`, `ip6gre_tunnel_locate()`, `ip6gre_tunnel_xmit()`, `ip6erspan_tunnel_xmit()`, `ip6gre_err()`, rtnl ops `ip6gre_link_ops` / `ip6gre_tap_ops` / `ip6erspan_tap_ops`.
- Dependencies/config: relies on shared IP tunnel/GRE helpers, IPv6 tunnel routing, ERSPAN helpers, metadata dst, per-net fallback device support, rtnl registration, and protocol registration for `IPPROTO_GRE`.
- Integration role: provides both configured and metadata-driven GRE receive/transmit paths over IPv6, plus userspace control through ioctl and rtnetlink.
- Risks: this is a large, stateful tunnel driver with many modes; lookup precedence across `(remote,local,key)` buckets and fallback devices is subtle; TX collect-metadata paths require valid tunnel metadata and correct AF; ioctl path and rtnetlink path both mutate overlapping tunnel state.
- Study notes: bucket selection uses four specificity classes and XORs address/key hashes; ERSPAN support reuses GRE key as session ID with extra version-specific validation and header generation.

## `sources/bpf-next/net/ipv6/ip6_icmp.c`
- Purpose: NAT-aware wrapper for sending ICMPv6 errors from ndo/tunnel contexts when conntrack NAT has rewritten the packet.
- Important symbols: `icmpv6_ndo_send()`.
- Dependencies/config: only built when both IPv6 and NF NAT are enabled; depends on conntrack/NAT state (`nf_ct_get()`, `IPS_NAT_MASK`) and falls back to plain `icmp6_send()`.
- Integration role: lets tunnel/offload code emit ICMPv6 errors using the pre-NAT source address expected by peers by temporarily rewriting `ipv6_hdr(skb_in)->saddr`.
- Risks: only adjusts source address, not broader packet context; clones shared skbs before mutation but silently drops to cleanup on malformed/non-writable packets.
- Study notes: this file is intentionally tiny; its value is preserving correct ICMP source behavior in NATed paths without forcing callers to understand conntrack internals.

## `sources/bpf-next/net/ipv6/ip6_input.c`
- Purpose: IPv6 receive path from L2 ingress through prerouting, route resolution, local delivery, multicast delivery, and protocol dispatch.
- Important symbols: `ip6_rcv_core()`, `ipv6_rcv()`, `ipv6_list_rcv()`, `ip6_rcv_finish_core()`, `ip6_protocol_deliver_rcu()`, `ip6_input()`, `ip6_mc_input()`, `tcp_v6_early_demux()`.
- Dependencies/config: uses netfilter hooks, early demux (`tcp_v6_early_demux`, `udp_v6_early_demux`), IPv6 extension parsing, xfrm policy checks, raw sockets, multicast routing, route input lookup, and L3 master device redirection.
- Integration role: central ingress orchestrator. It validates headers/addressing rules, trims payload, parses hop-by-hop options, optionally batches route-hinted skbs, and then dispatches to transport or extension-header handlers.
- Risks: correctness depends on many side conditions (`skb->dev`, dst validity, hopopt parsing, exthdr recursion count, tproxy/orphaning semantics); `ip6_extract_route_hint()` only reuses route hints when source-specific routing/custom rules/multipath are absent.
- Study notes: `ip6_protocol_deliver_rcu()` supports recursive resubmission for extension headers and UDP encapsulation style “final protocol returns next protocol”; multicast local-delivery decision is separate from multicast forwarding.

## `sources/bpf-next/net/ipv6/ip6_offload.c`
- Purpose: IPv6 GSO/GRO implementation and registration, including extension-header-aware segmentation/aggregation and encapsulation helpers for IP-in-IP cases.
- Important symbols: `ipv6_gso_segment()`, `ipv6_gro_receive()`, `ipv6_gro_complete()`, `ipv6_gro_pull_exthdrs()`, `ipv6_exthdrs_len()`, offload descriptors `sit_offload`, `ip4ip6_offload`, `ip6ip6_offload`, and `ipv6_offload_init()`.
- Dependencies/config: depends on generic GSO/GRO APIs, per-protocol IPv6 offload tables `inet6_offloads[]`, TCPv6/UDPv6 offload implementations, and extension-header offload registration from `ipv6_exthdrs_offload_init()`.
- Integration role: registers the Ethernet IPv6 packet offload plus IPv4-in-IPv6 and IPv6-in-IPv6 protocol offloads, making segmentation and GRO work across native and encapsulated IPv6 traffic.
- Risks: extension-header walking must stay aligned with per-protocol offload flags; UDP fragmentation handling mutates fragment header offsets during segmentation; several paths return `ERR_PTR(-EINVAL/-EPROTONOSUPPORT)` if GSO type/protocol combinations do not line up.
- Study notes: the code distinguishes native versus encapsulated UDP fragmentation cases and preserves inner header state for encapsulation by setting `skb->encapsulation` and inner protocol/header pointers.

## `sources/bpf-next/net/ipv6/ip6_offload.h`
- Purpose: small internal header declaring IPv6 offload init/exit hooks used by `ip6_offload.c`.
- Important symbols: `ipv6_exthdrs_offload_init()`, `udpv6_offload_init()/exit()`, `tcpv6_offload_init()`.
- Dependencies/config: header-only; consumers must supply the actual protocol offload implementations.
- Integration role: compilation boundary for IPv6 offload registration code and the protocol-specific offload units it wires together.
- Risks: no guards beyond the include guard; notably only UDP has an `exit` declaration here, while `ip6_offload.c` only uses init paths in the shown code.
- Study notes: this file matters mainly as a map of what offload subcomponents exist in this subtree.

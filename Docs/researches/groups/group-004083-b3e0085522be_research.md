## `sources/bpf-next/net/ipv6/seg6_local.c`
- Purpose: SRv6 local processing engine for `LWTUNNEL_ENCAP_SEG6_LOCAL`; it implements End/End.X/End.T/End.DX*/End.DT*/End.B6/End.BPF behaviors, plus netlink parsing/serialization for behavior configuration.
- Important symbols: `struct seg6_local_lwt` is the per-tunnel state; `struct seg6_action_desc` and `seg6_action_table[]` define required/optional attrs and packet handlers; `seg6_action_params[]` maps each netlink attr to parse/put/cmp/destroy callbacks.
- Flavor support: RFC8986 flavor logic is split between NEXT-C-SID helpers (`seg6_next_csid_*`) and PSP table-driven actions (`flv8986_act_tbl`, `seg6_local_flv8986_act_lookup()`); compile-time checks enforce byte-aligned locator/node-function defaults.
- Data plane dependencies: heavy use of IPv6/SRH helpers (`seg6_get_srh`, `seg6_validate_srh`, `seg6_do_srh_*`), routing lookups (`ip6_route_*`, `fib6_get_table`), netfilter hooks, HMAC validation behind `CONFIG_IPV6_SEG6_HMAC`, and optional VRF behavior behind `CONFIG_NET_L3_MASTER_DEV`.
- Integration role: registers `seg6_local_ops` with lwtunnel core, so route/lwt netlink state creation feeds directly into the packet input path `seg6_local_input()`; `fill_encap/get_encap_size/cmp_encap` make the state serializable and comparable from rtnetlink.
- Risks: many handlers mutate `skb` headers in-place and rely on correct pull/writeability state; optional and required attr sets must remain disjoint; per-CPU counter accounting and BPF SRH state use lock/RCU-sensitive paths; unsupported combinations may compile out silently via `#ifdef` and leave actions unavailable.
- Study notes: the file is organized as packet handlers first, then action tables, then netlink attr parsers/builders, then lwtunnel registration. Reading `seg6_action_table[]`, `parse_nla_action()`, and `seg6_local_input_core()` gives the control flow quickly.

## `sources/bpf-next/net/ipv6/sit.c`
- Purpose: SIT tunnel driver for IPv6-over-IPv4, plus IPv4-over-IPv4 and optional MPLS-over-IPv4 handling, including classic SIT, ISATAP, and optional 6rd support.
- Important symbols: `struct sit_net` stores per-netns tunnel hash tables and the fallback `sit0`; lookup/linking are handled by `ipip6_tunnel_lookup()`, `ipip6_tunnel_link()`, and `ipip6_tunnel_unlink()`.
- Receive/transmit paths: `ipip6_rcv()` handles IPv6 payloads with spoofing/ECN checks; `sit_tunnel_rcv()` handles IPv4/MPLS payloads; `ipip6_tunnel_xmit()` and `sit_tunnel_xmit__()` build outer IPv4 delivery using cached routes, PMTU logic, encapsulation metadata, and offload handling.
- Configuration surface: supports ioctl control (`SIOC*` tunnel ops, PRL ops, 6rd ops), rtnetlink (`sit_link_ops`), per-device `net_device_ops`, and per-netns fallback tunnel setup in `sit_init_net()`.
- Dependencies: reuses generic `ip_tunnel` infrastructure, XFRM tunnel registration (`sit_handler`, `ipip_handler`, optional `mplsip_handler`), route cache helpers, neighbour lookups for 6to4/ISATAP destination derivation, and optional `CONFIG_IPV6_SIT_6RD`.
- Risks: correctness depends on tunnel hashing and `rtnl`/RCU discipline; spoofing checks are subtle and mix 6rd, NAT exceptions, and ISATAP PRL semantics; changing tunnel keys relinks hash buckets and resets caches; fallback-tunnel behavior is special-cased throughout.
- Study notes: the core mental model is “per-net tunnel registry + shared `ip_tunnel` ops”. Follow `ipip6_tunnel_locate()`, `ipip6_newlink()/changelink()`, and the three receive handlers to understand most behavior.

## `sources/bpf-next/net/ipv6/syncookies.c`
- Purpose: IPv6 TCP syncookie generation, validation, and post-validation request socket reconstruction.
- Important symbols: `syncookie6_secret[2]` holds siphash keys; `msstab[]` is the IPv6-specific MSS bucket table; `secure_tcp_syn_cookie()` and `check_tcp_syn_cookie()` encode/decode cookies with time and MSS index packed into the sequence space.
- Dependencies: relies on siphash/random init, `tcp_cookie_time()`, generic TCP option parsing, timestamp-cookie helpers, `cookie_tcp_reqsk_alloc()`, and IPv6 route lookup via `ip6_dst_lookup_flow()` during ACK validation.
- Integration role: `__cookie_v6_init_sequence()` exports cookie sequence creation for SYN-ACK generation; `cookie_v6_check()` reconstructs a `request_sock`/child socket path for ACKs arriving under syncookie mode.
- Risks: only an MSS index is preserved, so option/state reconstruction is intentionally lossy; validation depends on cookie age window and timestamp decoding; failure paths increment syncookie stats and often collapse to `-EINVAL`/drop.
- Study notes: the file is compact. Read `__cookie_v6_init_sequence()`, `__cookie_v6_check()`, then `cookie_v6_check()` to see the full lifecycle from SYN cookie emission to ACK admission.

## `sources/bpf-next/net/ipv6/sysctl_net_ipv6.c`
- Purpose: registers IPv6 sysctl knobs globally and per-network-namespace, including route and ICMP subtrees.
- Important symbols: `ipv6_table_template[]` is the per-net template; `ipv6_rotable[]` is global-only; `ipv6_sysctl_net_init()` clones the template and retargets `.data` pointers from `init_net` to the current `struct net`.
- Configuration highlights: exposes flowlabel behavior, bind/echo/nonlocal-bind flags, IPv6 option size limits, multipath hash policy/fields, seg6 flowlabel, fib notification mode, and IOAM6 IDs with min/max handlers.
- Dependencies: uses generic sysctl handlers (`proc_dou8vec_minmax`, `proc_dointvec`, `proc_doulongvec_minmax`), IPv6 route/ICMP sysctl helper tables, netevent notifications for multipath hash updates, and optional CALIPSO knobs under `CONFIG_NETLABEL`.
- Integration role: `ipv6_sysctl_register()` installs the root read-only table under `init_net` and a pernet subsystem that creates `net/ipv6`, `net/ipv6/route`, and `net/ipv6/icmp` trees for each namespace.
- Risks: the per-net rebasing uses pointer arithmetic on copied `ctl_table` entries, so template/data layout assumptions matter; init/exit paths assume headers exist and free `ctl_table_arg` allocations in matching order.
- Study notes: the interesting part is not the individual sysctls but the namespace registration pattern and the notifier hooks in the two multipath handlers.

## `sources/bpf-next/net/ipv6/tcp_ao.c`
- Purpose: IPv6-specific helpers for TCP Authentication Option (TCP-AO, RFC5925), layered on top of generic AO infrastructure.
- Important symbols: `tcp_v6_ao_calc_key()` builds the RFC5925 KDF input block (`"TCP-AO"` label + IPv6 addresses/ports/ISNs) and derives a traffic key via `tcp_ao_calc_traffic_key()`.
- Entry points: `tcp_v6_ao_calc_key_*()` variants derive keys from skb/socket/request-sock context; `tcp_v6_ao_lookup()` and `_lookup_rsk()` resolve matching keys; `tcp_v6_ao_hash_pseudoheader()` and `tcp_v6_ao_hash_skb()` support MAC computation; `tcp_v6_parse_ao()` forwards setsockopt parsing to generic code.
- Dependencies: `tcp_sigpool`, generic AO lookup/hash helpers, IPv6 socket/request address fields, and l3 master ifindex lookup for scoped key matching.
- Integration role: this file is a thin AF_INET6 adapter consumed by the main TCPv6 stack, especially SYN-ACK hashing and established/request-sock key lookup.
- Risks: send/receive direction reverses address/port ordering and ISN placement, so misuse would silently compute the wrong key; `tcp_v6_ao_synack_hash()` allocates digest-sized temporary storage with `GFP_ATOMIC`.
- Study notes: this file is intentionally small. The key thing to verify when reading callers is which side’s addresses/ISNs are passed into each `_calc_key_*()` wrapper.

## `sources/bpf-next/net/ipv6/tcp_ipv6.c`
- Purpose: the main TCP-over-IPv6 implementation: connect, receive, error handling, SYN/SYN-ACK/request-sock lifecycle, dual-stack mapped-IPv4 behavior, reset/ACK generation, procfs dumping, and protocol registration.
- Important symbols: `ipv6_specific` and `ipv6_mapped` are the AF ops tables; `tcpv6_prot`/`tcpv6_protosw` register the protocol; `tcp6_request_sock_ops` and `tcp_request_sock_ipv6_ops` define IPv6 request-sock behavior including syncookies, MD5, and AO hooks.
- Connection and receive flow: `tcp_v6_connect()` handles native IPv6 plus v4-mapped fallback into `tcp_v4_connect()`; `tcp_v6_rcv()` does lookup, policy/hash/filter checks, time-wait/request-sock handling, and dispatch into `tcp_v6_do_rcv()`; `tcp_v6_syn_recv_sock()` builds accepted child sockets.
- Auth and control-plane integration: MD5 and AO are threaded through reset generation, SYN-ACK/ACK generation, request-sock setup, and child-socket cloning; syncookie hooks are wired through `cookie_v6_*`; procfs dumping is implemented by `tcp6_seq_ops`.
- Dependencies: broad coupling to IPv6 routing, XFRM, secure sequence/timestamp generation, MPTCP, PMTU update paths, PSP policy checks, generic TCP state machine helpers, and optional `CONFIG_TCP_MD5SIG`, `CONFIG_TCP_AO`, `CONFIG_SYN_COOKIES`, `CONFIG_PROC_FS`.
- Risks: this is highly stateful code with many protocol forks: native IPv6 vs mapped IPv4, listen vs request-sock vs established vs time-wait, normal handshake vs syncookies, MD5 vs AO. Subtle points include restoring `IP6CB` into `TCP_SKB_CB`, preserving ext-header lengths, and correct RST signing/authentication.
- Study notes: good entry points are `tcp_v6_connect()`, `tcp_v6_rcv()`, `tcp_v6_do_rcv()`, `tcp_v6_syn_recv_sock()`, and `tcp_v6_send_reset()`. Those cover most behavior; the rest is feature glue and registration.

## `sources/bpf-next/net/ipv6/tcpv6_offload.c`
- Purpose: TCPv6 GSO/GRO offload support, including fraglist-aware GRO and segmentation-time checksum repair.
- Important symbols: `tcp6_gro_receive()` validates pseudoheader checksum and feeds GRO; `tcp6_gro_complete()` finalizes checksum/GSO metadata; `tcp6_gso_segment()` handles segmentation for normal and fraglist skbs.
- Fraglist handling: `tcp6_check_fraglist_gro()` marks `NAPI_GRO_CB(skb)->is_flist` by consulting established-socket lookup when GRO fraglist is enabled; `__tcp6_gso_segment_list()` and `__tcpv6_gso_segment_list_csum()` repair per-segment TCP checksums if ports or IPv6 addresses differ across a list.
- Dependencies: generic TCP GRO/GSO helpers, IPv6 pseudoheader checksum helpers, inet6 established lookup, and `ip6_offload.h`.
- Integration role: `tcpv6_offload_init()` registers a `net_offload` entry for `IPPROTO_TCP` in the IPv6 offload table.
- Risks: assumes header pulls and encapsulation offsets are valid; fraglist paths are conditional on device features and can bypass normal pseudoheader recomputation; checksum fixups mutate headers across a segmented list in place.
- Study notes: the file is small and mechanical. Focus on the distinction between regular GSO and `SKB_GSO_FRAGLIST`, since that is where most IPv6-specific logic lives.

## `sources/bpf-next/net/ipv6/tunnel6.c`
- Purpose: generic protocol/dispatch layer for IP-in-IPv6 tunnel handlers, supporting IPv6 payloads, IPv4 payloads, and optional MPLS payloads over IPv6.
- Important symbols: global RCU lists `tunnel6_handlers`, `tunnel46_handlers`, `tunnelmpls6_handlers`; registration APIs `xfrm6_tunnel_register()` / `_deregister()` keep handlers sorted by unique `priority`.
- Receive/error paths: `tunnel6_rcv()`, `tunnel46_rcv()`, and `tunnelmpls6_rcv()` pull the minimal inner header, walk the registered handlers, and send ICMPv6 port unreachable if nobody claims the packet; corresponding `*_err()` functions fan out ICMP errors.
- Dependencies: `inet6_add_protocol()`/`inet6_del_protocol()`, XFRM tunnel handler structs, `icmpv6_send()`, and optional `CONFIG_INET6_XFRM_TUNNEL` input-afinfo callback registration.
- Integration role: this is infrastructure, not a concrete tunnel driver. Other modules register `struct xfrm6_tunnel` instances here and receive packets/errors according to family and priority.
- Risks: handler ordering is priority-sensitive and duplicate priorities are rejected; deregistration relies on `synchronize_net()` for RCU safety; unsupported/unhandled traffic is actively answered with ICMPv6 errors.
- Study notes: read `xfrm6_tunnel_register()`, then the three `*_rcv()` functions, then `tunnel6_init()` to understand the whole module.

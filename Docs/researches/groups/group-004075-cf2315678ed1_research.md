## `sources/bpf-next/net/ipv4/udp.c`
- Purpose and role: core IPv4 UDP implementation, covering bind/port allocation, lookup/hash tables, send/receive paths, socket lifecycle, procfs iteration, per-netns table setup, and protocol registration via `struct proto udp_prot`.
- Important symbols and dependencies: `udp_lib_get_port()`, `__udp4_lib_lookup()`, `udp_sendmsg()`, `udp_recvmsg()`, `udp_rcv()`, `udp_lib_unhash()/rehash()`, GRO/GSO helpers, BPF hooks (`BPF_CGROUP_RUN_PROG_*`, `bpf_sk_lookup_enabled`), reuseport, XFRM, tunnel encapsulation, procfs/BPF iterators, and per-netns `udp_table`/`sysctl_udp_mem`.
- Risks and study notes: correctness depends on multi-hash locking/RCU ordering and careful memory accounting (`udp_rmem_release()`, producer queues); lookup fallback paths explicitly handle rehash races; tunnel/BPF/reuseport branches materially change receive and error behavior; good study anchors are port bind conflict rules, hash4 fast path, receive queue split (`sk_receive_queue` vs `reader_queue`), and how `udp_prot` wires this file into the socket layer.

## `sources/bpf-next/net/ipv4/udp_bpf.c`
- Purpose and role: swaps UDP sockets onto BPF-aware protocol vtables so `sk_psock`/sockmap data can participate in UDP `recvmsg`, readability, `close`, and `SIOCINQ` behavior.
- Important symbols and dependencies: `udp_bpf_recvmsg()`, `udp_bpf_ioctl()`, `udp_bpf_update_proto()`, `udp_bpf_rebuild_protos()`, `sk_psock_get/put()`, `sk_msg_recvmsg()`, `sock_replace_proto()`, base `udp_prot`, and lazily rebuilt IPv6 proto state via `udpv6_prot_saved`.
- Risks and study notes: behavior splits between normal UDP queues and psock ingress queues, so readability and byte counts intentionally diverge from plain UDP; IPv6 proto rebuild is concurrency-sensitive and guarded by `smp_load/store` plus spinlock; study this alongside `udp_prot.psock_update_sk_prot` in `udp.c`.

## `sources/bpf-next/net/ipv4/udp_diag.c`
- Purpose and role: SOCK_DIAG/inet_diag support for enumerating, querying, and optionally destroying UDP sockets over netlink.
- Important symbols and dependencies: `udp_diag_dump()`, `udp_diag_dump_one()`, `udp_diag_get_info()`, optional `udp_diag_destroy()`, lookup through `__udp4_lib_lookup()`/`__udp6_lib_lookup()`, and formatting via `inet_sk_diag_fill()`.
- Risks and study notes: dump walks primary UDP hash buckets under per-bucket locks, so iteration state in `cb->args[]` matters; single-socket lookup uses historical src/dst conventions noted in comments; destruction is gated by socket cookies and `CONFIG_INET_DIAG_DESTROY`.

## `sources/bpf-next/net/ipv4/udp_offload.c`
- Purpose and role: IPv4 UDP GSO/GRO/offload implementation, including UDP tunnel segmentation, GRO aggregation/completion, fraglist handling, and module registration as the UDP net offload backend.
- Important symbols and dependencies: `skb_udp_tunnel_segment()`, `__udp_gso_segment()`, `udp4_ufo_fragment()`, `udp_gro_receive()`, `udp4_gro_receive()`, `udp4_gro_complete()`, tunnel GRO static-call machinery, and dependencies on `net/gso.h`, `net/gro.h`, `udp_tunnel`, and offload tables.
- Risks and study notes: checksum adjustment logic is subtle across partial GSO, fraglists, encapsulation, and remcsum offload; tunnel GRO has dynamic dispatch with type refcounting and a static key; good entry points are `udp4_ufo_fragment()` for TX and `udp4_gro_receive()`/`udp_gro_complete()` for RX aggregation.

## `sources/bpf-next/net/ipv4/udp_tunnel_core.c`
- Purpose and role: shared IPv4 UDP tunnel utilities for creating kernel UDP sockets, configuring encap/GRO hooks, notifying NIC offload code about listening ports, building tunneled UDP headers, and route lookup for tunnel transmit.
- Important symbols and dependencies: `udp_sock_create4()`, `setup_udp_tunnel_sock()`, `udp_tunnel_push_rx_port()/drop_rx_port()`, `udp_tunnel_notify_add_rx_port()/del_rx_port()`, `udp_tunnel_xmit_skb()`, `udp_tunnel_dst_lookup()`, and metadata helper `udp_tun_rx_dst()`.
- Risks and study notes: setup mutates live socket callbacks and enables GRO/offload side effects; GRO lookup registration is restricted to wildcard, kernel-owned sockets; route lookup uses optional `dst_cache`; pair this with `udp.c` encapsulation hooks and `udp_tunnel_nic.c` hardware-port tracking.

## `sources/bpf-next/net/ipv4/udp_tunnel_nic.c`
- Purpose and role: manages NIC UDP tunnel port offload state, tracking requested tunnel ports per device, syncing them to hardware asynchronously, replaying missed ports, and exposing driver ops through `udp_tunnel_nic_ops`.
- Important symbols and dependencies: `struct udp_tunnel_nic`, per-entry flags/use counts, `udp_tunnel_nic_device_sync_*()`, add/del/replay/flush paths, notifier-based lifecycle (`NETDEV_REGISTER/UNREGISTER/UP/GOING_DOWN`), workqueue execution, and driver-provided `udp_tunnel_nic_info`.
- Risks and study notes: complex state machine around queued add/del ops, failed ops, frozen entries during replay, shared tables across devices, and `missed` overflow tracking; correctness depends on RTNL plus internal mutex ordering; best study path is register -> add/del port -> queued sync -> replay on capacity recovery.

## `sources/bpf-next/net/ipv4/udp_tunnel_stub.c`
- Purpose and role: minimal symbol definition for the global `udp_tunnel_nic_ops` pointer when the real NIC support module provides the implementation elsewhere.
- Important symbols and dependencies: single exported symbol `udp_tunnel_nic_ops`; consumers must tolerate it being `NULL`.
- Risks and study notes: acts as ABI glue more than logic; useful mainly to understand how tunnel NIC helpers are decoupled from optional module initialization in `udp_tunnel_nic.c`.

## `sources/bpf-next/net/ipv4/xfrm4_input.c`
- Purpose and role: IPv4 XFRM/IPsec receive-side glue, especially UDP encapsulation handling for ESP-in-UDP and GRO handoff into ESP processing.
- Important symbols and dependencies: `xfrm4_transport_finish()`, `xfrm4_udp_encap_rcv()`, `xfrm4_gro_udp_encap_rcv()`, `xfrm4_rcv()`, helper `__xfrm4_udp_encap_rcv()`, and dependencies on XFRM offload, GRO, routing, and UDP socket `encap_type`.
- Risks and study notes: encapsulation logic distinguishes keepalives, IKE, and ESP payloads by peeking into UDP payload bytes; packet header surgery (`tot_len`, pulls, transport header reset) must stay consistent before handing to XFRM core; study this with `udp.c` `UDP_ENCAP` sockopt handling.

## `sources/bpf-next/net/ipv4/xfrm4_output.c`
- Purpose and role: IPv4 XFRM/IPsec transmit-side wrapper that routes packets through post-routing netfilter and XFRM output, plus local MTU error reporting.
- Important symbols and dependencies: `xfrm4_output()`, internal `__xfrm4_output()`, and `xfrm4_local_error()`; depends on `NF_HOOK_COND`, `dst_output()`, and `xfrm_output()`.
- Risks and study notes: logic is intentionally small but sensitive to reroute flag handling (`IPSKB_REROUTED`) and whether a dst carries an `xfrm_state`; local error uses inner header when encapsulated, which matters for PMTU/user-visible EMSGSIZE.

## `sources/bpf-next/net/ipv4/xfrm4_policy.c`
- Purpose and role: AF_INET XFRM policy/dst integration, providing route lookup, source selection, dst filling, PMTU/redirect forwarding, dst ops, and per-netns sysctl setup.
- Important symbols and dependencies: `xfrm4_dst_lookup()`, `xfrm4_get_saddr()`, `xfrm4_fill_dst()`, `xfrm4_update_pmtu()`, `xfrm4_redirect()`, `xfrm4_dst_ops_template`, `xfrm4_policy_afinfo`, and per-net `xfrm4_gc_thresh` sysctl registration.
- Risks and study notes: `xfrm_dst` inherits selected route properties from an underlying `rtable`, so mismatches here affect transformed route semantics; per-netns sysctl table cloning must match lifetime of `net->ipv4.xfrm4_hdr`; study this as the policy-side counterpart to `xfrm4_state.c` and `xfrm4_output.c`.

## `sources/bpf-next/net/ipv4/xfrm4_protocol.c`
- Purpose and role: multiplexer/registry for IPv4 XFRM transport protocols (`ESP`, `AH`, `IPComp`), dispatching packet handlers, ICMP error callbacks, and encapsulated input to registered protocol handlers.
- Important symbols and dependencies: handler lists `esp4_handlers`/`ah4_handlers`/`ipcomp4_handlers`, `xfrm4_rcv_encap()`, per-protocol receive/error functions, `xfrm4_protocol_register()/deregister()`, protocol registration via `inet_add_protocol()/inet_del_protocol()`, and `xfrm_input_register_afinfo()`.
- Risks and study notes: handlers are priority-ordered linked lists under RCU, with mutation serialized by `xfrm4_protocol_mutex`; deregistration waits with `synchronize_net()`, so lifetime assumptions matter; good study path is how encapsulated UDP/ESP from `xfrm4_input.c` lands here.

## `sources/bpf-next/net/ipv4/xfrm4_state.c`
- Purpose and role: registers the AF_INET XFRM state operations table.
- Important symbols and dependencies: `xfrm4_state_afinfo` binds `xfrm4_output`, `xfrm4_transport_finish`, and `xfrm4_local_error`; `xfrm4_state_init()` registers it with core XFRM state code.
- Risks and study notes: small file but central glue; actual behavior lives in referenced helpers, so this is mainly useful to map the AF-specific state hook surface.

## `sources/bpf-next/net/ipv4/xfrm4_tunnel.c`
- Purpose and role: IPv4 IP-in-IP XFRM tunnel type/module, registering the `IPPROTO_IPIP` transform and XFRM tunnel handlers for AF_INET and optionally AF_INET6.
- Important symbols and dependencies: `ipip_type`, `ipip_init_state()`, `ipip_output()`, `ipip_xfrm_rcv()`, `xfrm_tunnel_handler`, optional `xfrm64_tunnel_handler`, and module init/exit registration with XFRM type/tunnel registries.
- Risks and study notes: state init strictly forbids non-tunnel mode and forbids encapsulation; registration ordering and cleanup paths matter because both transform type and tunnel handlers must stay paired; study with `xfrm4_protocol.c` for inbound dispatch context.

## `sources/bpf-next/net/ipv6/Kconfig`
- Purpose and role: configuration surface for the IPv6 stack and many optional features, including IPsec transforms, tunnels, routing features, multicast, SRv6, FOU, and related dependencies/selects.
- Important symbols and dependencies: top-level `IPV6`, transform configs (`INET6_AH`, `INET6_ESP`, `INET6_IPCOMP`, `INET6_ESP_OFFLOAD`, `INET6_ESPINTCP`), tunnel configs (`IPV6_SIT`, `IPV6_TUNNEL`, `IPV6_GRE`, `IPV6_FOU*`, `IPV6_VTI`), routing/multicast options, and numerous `select` relationships into XFRM, DST cache, LWTUNNEL, crypto, and netfilter.
- Risks and study notes: many visible source files in this work item are conditionally compiled based on these symbols; build behavior and available UDP/XFRM tunnel paths differ materially with `CONFIG_IPV6`, `CONFIG_XFRM`, and transform/tunnel booleans/tristates.

## `sources/bpf-next/net/ipv6/Makefile`
- Purpose and role: build composition for the IPv6 networking subtree, defining the `ipv6.o` aggregate and which IPv6/XFRM/tunnel objects are built under specific Kconfig symbols.
- Important symbols and dependencies: `ipv6-y` core object list includes `udp.o` and `udp_offload.o`; conditional additions wire in sysctl, mroute, XFRM (`xfrm6_*`), procfs, SRv6, IOAM, FOU, UDP tunnel support (`ip6_udp_tunnel.o`), and standalone modules such as `ah6.o`, `esp6.o`, `ipcomp6.o`, `xfrm6_tunnel.o`.
- Risks and study notes: this file is the ABI/build map showing which IPv6 objects accompany the IPv4 UDP/XFRM pieces; useful for confirming cross-file integration boundaries without inferring hidden code paths.

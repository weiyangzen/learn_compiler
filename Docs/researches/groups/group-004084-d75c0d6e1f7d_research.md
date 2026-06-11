## `sources/bpf-next/net/ipv6/udp.c`
Core IPv6 UDP protocol implementation: socket init/destruct, bind/hash/rehash, receive/send paths, lookup, multicast delivery, ICMPv6 error handling, procfs exposure, and protocol registration. It is the main glue between generic UDP helpers and IPv6-specific addressing/routing/XFRM/BPF behavior.

Important symbols and configuration:
- `udpv6_prot`, `udpv6_protosw`, `udpv6_init()/udpv6_exit()` register the IPv6 UDP proto and protocol switch.
- Lookup pipeline is split across `udp6_ehashfn`, `udp_v6_get_port`, `udp_v6_rehash`, `compute_score`, `udp6_lib_lookup{1,2,4}`, and `__udp6_lib_lookup`.
- RX path centers on `udpv6_rcv`, `udpv6_queue_rcv_skb`, `udpv6_recvmsg`; TX path on `udpv6_sendmsg`, `udp_v6_send_skb`, `udp_v6_push_pending_frames`.
- Optional behavior is heavily feature-gated: `CONFIG_BASE_SMALL`, `CONFIG_NF_TPROXY_IPV6`, `CONFIG_NF_SOCKET_IPV6`, `CONFIG_PROC_FS`, `CONFIG_BPF_SYSCALL`, plus static keys `bpf_sk_lookup_enabled` and `udpv6_encap_needed_key`.

Dependencies and integration role:
- Relies on generic UDP helpers (`udp_lib_*`, `udp_sendmsg`, `udp_push_pending_frames`), IPv6 routing/output (`ip6_*`), XFRM policy checks, GRO/GSO helpers, reuseport selection, and cgroup BPF hooks.
- Integrates with tunnel/encapsulation support via `encap_rcv`, `encap_err_lookup`, `encap_err_rcv`, and GRO cleanup/enable helpers.
- Publishes `/proc/net/udp6` via `udp6_proc_init/exit`.

Risks and study notes:
- Socket lookup is performance-critical and race-aware; `lookup1` is explicitly a fallback for address-change/rehash races.
- Dual-stack behavior is subtle: multiple branches special-case v4-mapped IPv6 addresses and dispatch into IPv4 helpers.
- Checksum behavior is nuanced, especially zero-checksum acceptance for RFC 6936 tunnel cases and jumbogram handling.
- Corking and pending-frame state (`up->pending`, `up->len`) matter for send-path correctness and teardown.

## `sources/bpf-next/net/ipv6/udp_offload.c`
IPv6 UDP GRO/GSO/UFO offload support. This file handles segmentation of outbound UDPv6 packets and aggregation/completion of inbound GRO flows.

Important symbols and configuration:
- `udp6_ufo_fragment` handles software UFO and UDP GSO segmentation, including fragment-header insertion for IPv6 fragmentation.
- `udp6_gro_receive` validates/normalizes checksum state, optionally looks up tunnel sockets, and defers to generic `udp_gro_receive`.
- `udp6_gro_complete` finalizes GRO packets and sets `SKB_GSO_FRAGLIST` / `SKB_GSO_UDP_L4` when fraglist aggregation is used.
- `udpv6_offload_init/exit` register/unregister `net_hotdata.udpv6_offload`.

Dependencies and integration role:
- Depends on IPv6 checksum helpers, generic GSO/GRO code, UDP segmentation helpers, and `__udp6_lib_lookup`.
- Ties UDPv6 into the IPv6 offload registry through `inet6_add_offload`.

Risks and study notes:
- `udp6_ufo_fragment` mutates header layout in-place; headroom and extension-header positioning are easy failure points.
- GRO path conditionally does socket lookup only when encapsulation support is enabled, so tunnel behavior spans this file and `udp.c`.
- Software UFO computes full UDP checksum before fragmentation; checksum/offload assumptions are central to correctness.

## `sources/bpf-next/net/ipv6/xfrm6_input.c`
IPv6 XFRM/IPsec receive-side helper code. It bridges IPv6 packets, ESP-in-UDP decapsulation, GRO handling, and generic xfrm input/state lookup.

Important symbols and configuration:
- `xfrm6_rcv_spi` seeds skb control blocks and calls `xfrm_input`.
- `xfrm6_transport_finish` restores protocol/header state after transport-mode processing and reinjects through IPv6 receive or GRO reinjection paths.
- `xfrm6_udp_encap_rcv` and `xfrm6_gro_udp_encap_rcv` detect ESP-in-UDP versus keepalive/IKE traffic and hand ESP to XFRM.
- `xfrm6_input_addr` performs inbound SA lookup with progressively wider wildcard matching.

Dependencies and integration role:
- Uses generic XFRM infrastructure (`xfrm_input`, `xfrm_state_lookup_byaddr`, `secpath_set`), IPv6 GRO, and UDP encapsulation hooks.
- Complements `udp.c` tunnel receive/error paths and `xfrm6_protocol.c` protocol demux.

Risks and study notes:
- Encapsulation parsing is deliberately conservative; keepalive/IKE versus ESP classification is a key correctness boundary.
- `xfrm6_transport_finish` has separate GRO and non-GRO reinjection logic; L2 header preservation matters when VLANs exist.
- SA lookup in `xfrm6_input_addr` accepts wildcard states under specific flags; policy/state mismatches are easy to misunderstand.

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

## `sources/bpf-next/net/ipv6/xfrm6_policy.c`
IPv6 XFRM policy/address-family support. It provides dst lookup, source address selection, xfrm dst operations, per-net sysctl setup, and subsystem init/teardown.

Important symbols and configuration:
- `xfrm6_dst_lookup`, `xfrm6_get_saddr`, `xfrm6_fill_dst` implement AF_INET6 policy callbacks.
- `xfrm6_dst_ops_template` defines dst operations like PMTU update, redirect, destroy, ifdown, and local output.
- `xfrm6_policy_afinfo` is registered/unregistered by `xfrm6_policy_init/fini`.
- `CONFIG_SYSCTL` gates `xfrm6_gc_thresh` registration under `net/ipv6`.

Dependencies and integration role:
- Depends on IPv6 routing (`ip6_route_output`, `ipv6_dev_get_saddr`, `ip6_blackhole_route`), dst core, l3mdev helpers, and generic xfrm policy registration.
- `xfrm6_init` composes policy, state, protocol, pernet ops, and NAT keepalive initialization.

Risks and study notes:
- `xfrm6_fill_dst` copies selected route state into xfrm dst and preserves uncached rt6 linkage; lifetime/ifdown behavior is nontrivial.
- Init/unwind ordering in `xfrm6_init` is explicit and worth following when tracking registration failures.

## `sources/bpf-next/net/ipv6/xfrm6_protocol.c`
IPv6 XFRM protocol multiplexer for ESP, AH, and IPComp. It maintains per-protocol handler chains and connects them to the IPv6 protocol layer.

Important symbols and configuration:
- `esp6_handlers`, `ah6_handlers`, `ipcomp6_handlers` are RCU-protected handler lists ordered by priority.
- `xfrm6_rcv_encap` dispatches encapsulated inbound packets to protocol-specific input handlers, creating a route if `skb_dst` is missing.
- `xfrm6_protocol_register/deregister` manage handler insertion/removal and dynamically add/remove the corresponding IPv6 protocol handler.
- `xfrm6_input_afinfo` is registered via `xfrm_input_register_afinfo`.

Dependencies and integration role:
- Depends on `inet6_add_protocol`/`inet6_del_protocol`, IPv6 routing for input lookup, and generic XFRM input callbacks.
- This is the central demux layer used by the rest of IPv6 XFRM receive processing.

Risks and study notes:
- Handlers return `-EINVAL` to mean “not mine”; this sentinel drives chain traversal.
- Dynamic protocol registration means handler-list emptiness affects actual protocol presence in the stack.

## `sources/bpf-next/net/ipv6/xfrm6_state.c`
Minimal AF_INET6 XFRM state registration file. It binds the IPv6 family to the output, transport-finish, and local-error helpers defined elsewhere.

Important symbols and configuration:
- `xfrm6_state_afinfo` sets `.family = AF_INET6`, `.proto = IPPROTO_IPV6`, `.output = xfrm6_output`, `.transport_finish = xfrm6_transport_finish`, `.local_error = xfrm6_local_error`.
- `xfrm6_state_init/fini` register and unregister the AF info.

Dependencies and integration role:
- Pure glue to generic XFRM state registration; depends on implementations in `xfrm6_output.c` and `xfrm6_input.c`.
- This file is the family binding point rather than a logic-heavy implementation file.

Risks and study notes:
- Small but important: if state registration fails, most of the rest of IPv6 XFRM plumbing cannot engage.

## `sources/bpf-next/net/ipv6/xfrm6_tunnel.c`
IPv6 XFRM tunnel-type implementation plus per-net SPI allocation for IPv6 tunnel mode. It supports inbound tunnel receive, tunnel xfrm type registration, and lifecycle of SPI mappings keyed by address.

Important symbols and configuration:
- `struct xfrm6_tunnel_net` holds per-net hash tables for SPI-by-address and SPI-by-SPI.
- `xfrm6_tunnel_spi_lookup/alloc_spi` and helpers manage refcounted SPI assignment for source addresses.
- `xfrm6_tunnel_rcv` looks up SPI from source address and feeds `xfrm6_rcv_spi`.
- `xfrm6_tunnel_type` defines the IPv6 tunnel xfrm type; module init registers both the type and two tunnel handlers (`AF_INET6` and `AF_INET`).

Dependencies and integration role:
- Depends on generic xfrm type/tunnel registration, pernet subsystem support, IPv6 header parsing, and RCU/refcounted hash management.
- Complements the broader XFRM IPv6 stack by providing the tunnel-mode type-specific behavior.

Risks and study notes:
- SPI allocation is global per netns and protected by a single spinlock; lookup and free paths mix BH/RCU/refcount semantics.
- `xfrm6_tunnel_destroy` frees SPI association based on `x->props.saddr`; state/address lifecycle is therefore central to correctness.

## `sources/bpf-next/net/iucv/Kconfig`
Kconfig for S390 IUCV networking pieces.

Important symbols and configuration:
- `CONFIG_IUCV` is `def_tristate y if S390`; prompt indicates z/VM-only inter-user communication support.
- `CONFIG_AFIUCV` is `def_tristate m if QETH_L3 || IUCV`; it enables AF_IUCV sockets over z/VM IUCV or HiperSockets.

Dependencies and integration role:
- Both depend on `S390`; `AFIUCV` additionally follows `QETH_L3 || IUCV`.
- These symbols drive the `net/iucv/Makefile` object selection.

Risks and study notes:
- Feature availability is architecture- and environment-specific; the code later explicitly checks `machine_is_vm()` and runtime transport availability.

## `sources/bpf-next/net/iucv/Makefile`
Build rules for the IUCV networking subtree.

Important symbols and configuration:
- `obj-$(CONFIG_IUCV) += iucv.o`
- `obj-$(CONFIG_AFIUCV) += af_iucv.o`

Dependencies and integration role:
- Build output is directly keyed off the Kconfig symbols from the same directory.
- Separates the low-level IUCV base infrastructure (`iucv.o`) from the AF_IUCV socket layer (`af_iucv.o`).

Risks and study notes:
- None in logic; this file is useful for tracing which runtime pieces exist under different S390 configs.

## `sources/bpf-next/net/iucv/af_iucv.c`
AF_IUCV socket protocol implementation for S390, supporting two transports: classic z/VM IUCV and HiperSockets framing over Ethernet. It implements socket lifecycle, bind/connect/listen/accept, send/recv, poll, shutdown, socket options, and transport callbacks.

Important symbols and configuration:
- `iucv_proto`, `iucv_sock_ops`, `iucv_sock_family_ops`, `afiucv_init/exit` register the family and protocol.
- `struct iucv_sock_list iucv_sk_list` is the global socket registry used for name-based lookup and incoming connection matching.
- The transport split is pervasive: `AF_IUCV_TRANS_IUCV` uses `pr_iucv->path_*` and message APIs, while `AF_IUCV_TRANS_HIPER` uses `struct af_iucv_trans_hdr` frames and `dev_queue_xmit`.
- Key helpers include `iucv_sock_close`, `iucv_sock_sendmsg`, `iucv_sock_recvmsg`, `iucv_callback_*` for classic IUCV, and `afiucv_hs_callback_*` plus `afiucv_hs_rcv` for HiperSockets.

Dependencies and integration role:
- Depends on the base IUCV interface (`pr_iucv`/`iucv_if`), S390/EBCDIC conversion helpers, network-device notifier callbacks, and socket core.
- Bridges high-level socket semantics to two backend transports with different flow-control and connection-establishment models.

Risks and study notes:
- Locking is dense: global socket-list rwlock, per-socket `lock_sock`, BH socket locking in callbacks, and message/backlog queue spinlocks.
- Flow control differs by transport: classic IUCV uses path message limits and completion callbacks; Hiper uses window advertisements and transmit notifications.
- Message representation is special: small payloads may ride in IPRMDATA with AF_IUCV-specific conventions for length encoding and shutdown markers.
- The code does many EBCDIC/ASCII conversions on IDs/names; those transformations are part of protocol correctness.

## `sources/bpf-next/net/iucv/iucv.c`
Low-level S390 IUCV infrastructure. It exposes the `iucv_if` API, manages CP command invocations, interrupt buffers, path/message operations, handler registration, CPU hotplug integration, and interrupt dispatch.

Important symbols and configuration:
- `iucv_if` exports function pointers for path/message operations and handler registration.
- CP command interface is built around `union iucv_param`, command-specific packed structs, and `iucv_call_b2f0`.
- Runtime state includes `iucv_handler_list`, `iucv_path_table`, per-CPU `iucv_param*`/`iucv_irq_data*`, CPU masks for declared buffers and enabled IRQs, plus task/work queues for interrupt delivery.
- Core exported APIs: `iucv_register/unregister`, `iucv_path_*`, `iucv_message_*`, `__iucv_message_receive/send`.

Dependencies and integration role:
- Deeply tied to S390 VM facilities: external IRQ registration, `system_ctl_*`, CP hotplug callbacks, DMA-addressable memory, and EBCDIC conversion.
- Serves as the backend consumed by `af_iucv.c` and potentially other IUCV users via `struct iucv_handler`.

Risks and study notes:
- Concurrency model is unusual: fast-path tasklet delivery for most interrupts, workqueue delivery for path-pending interrupts, plus explicit serialization with `iucv_table_lock` and `iucv_active_cpu`.
- CPU hotplug and “one non-SMP-capable handler” logic affect which CPUs are allowed to receive IUCV interrupts.
- `iucv_cleanup_queue` exists specifically to avoid stale pathid reuse races after sever/connect operations.
- Message APIs support both direct buffers and buffer lists (`IUCV_IPBUFLST`), and some paths bypass local BH locking (`__iucv_*` variants).

## `sources/bpf-next/net/kcm/Kconfig`
Kconfig for AF_KCM.

Important symbols and configuration:
- `CONFIG_AF_KCM` is tristate, depends on `INET`, and selects `BPF_SYSCALL` and `STREAM_PARSER`.
- Help text describes KCM as multiplexing message-based protocols over kernel connections like TCP.

Dependencies and integration role:
- Explains why the implementation later assumes TCP lower sockets, BPF socket filters, and strparser support.

Risks and study notes:
- The `select` lines are significant: BPF parser programs and stream parser infrastructure are mandatory for the implementation.

## `sources/bpf-next/net/kcm/Makefile`
Build rules for KCM.

Important symbols and configuration:
- `obj-$(CONFIG_AF_KCM) += kcm.o`
- `kcm-y := kcmsock.o kcmproc.o`

Dependencies and integration role:
- `kcmsock.o` contains the protocol logic; `kcmproc.o` adds procfs visibility.
- Enabled only when `CONFIG_AF_KCM` is set.

Risks and study notes:
- Useful for locating the split between runtime behavior and observability.

## `sources/bpf-next/net/kcm/kcmproc.c`
Procfs reporting for KCM state and aggregate statistics. It exposes per-net `/proc/net/kcm` and `/proc/net/kcm_stats`.

Important symbols and configuration:
- Iteration over mux objects is implemented with `kcm_seq_start/next/stop/show` using RCU on `knet->mux_list`.
- Formatting helpers: `kcm_format_mux_header`, `kcm_format_mux`, `kcm_format_sock`, `kcm_format_psock`.
- `kcm_stats_seq_show` aggregates stats from per-net, per-mux, and per-psock structures under `knet->mutex` and `mux->lock`.
- `CONFIG_PROC_FS` gates the whole file; `kcm_proc_init/exit` register per-net proc entries.

Dependencies and integration role:
- Depends on runtime structures defined by `kcmsock.c` and `net/kcm.h`.
- Pure observability layer; no protocol behavior changes.

Risks and study notes:
- Stats are aggregated across mutable objects using a mix of mutex and spinlock protection; output is observational, not transactional.
- Good entry point for understanding KCM object model: mux -> kcm sockets + psocks.

## `sources/bpf-next/net/kcm/kcmsock.c`
Main AF_KCM implementation. It creates KCM sockets and muxes, attaches TCP sockets as parser-backed psocks, routes complete messages from psocks to KCM sockets, and multiplexes KCM transmit queues onto available psocks.

Important symbols and configuration:
- Core types are `kcm_sock`, `kcm_psock`, and `kcm_mux`; object caches are `kcm_psockp` and `kcm_muxp`.
- RX path centers on `reserve_rx_kcm`, `kcm_rcv_strparser`, `kcm_queue_rcv_skb`, `unreserve_rx_kcm`, and `kcm_recvmsg`.
- TX path centers on `reserve_psock`, `kcm_write_msgs`, `psock_write_space`, `kcm_sendmsg`, `kcm_tx_work`, and `unreserve_psock`.
- Control plane includes `kcm_attach`, `kcm_unattach`, `kcm_ioctl` (`SIOCKCMATTACH`, `SIOCKCMUNATTACH`, `SIOCKCMCLONE`), `kcm_setsockopt/getsockopt` for `KCM_RECV_DISABLE`, and `kcm_release`.

Dependencies and integration role:
- Requires TCP lower sockets, `strparser`, BPF socket-filter programs, workqueues, and per-net registration.
- Implements a message-oriented socket family on top of stream sockets by having BPF determine message boundaries.

Risks and study notes:
- Concurrency is the main complexity: per-mux `lock` and `rx_lock`, lower-socket callback locking, KCM socket locking, workqueue callbacks, and lockless reads coordinated with memory barriers.
- RX fairness/backpressure is explicit: KCM sockets wait in `kcm_rx_waiters`, psocks can hold one ready message, and overflow falls back to `rx_hold_queue`.
- TX retries are not just transient `EAGAIN`; hard lower-socket send failures abort psocks to avoid framing desynchronization and then retry messages from the start.
- Partial `SOCK_SEQPACKET` send state is kept in `kcm->seq_skb`; message-fragment bookkeeping in `kcm_tx_msg` is important for follow-up reads.

## `sources/bpf-next/net/key/Makefile`
Build rule for the net/key subtree’s AF_KEY socket implementation.

Important symbols and configuration:
- `obj-$(CONFIG_NET_KEY) += af_key.o`

Dependencies and integration role:
- Connects the AF_KEY implementation object to the `CONFIG_NET_KEY` Kconfig symbol.

Risks and study notes:
- No logic here; it is only a build inclusion point.

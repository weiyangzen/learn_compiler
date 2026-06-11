## `sources/bpf-next/net/wireless/wext-core.c`
- Purpose: central Wireless Extensions core for ioctl dispatch, event formatting, per-net netlink event queuing, and helper stream builders.
- Important symbols/config: `standard_ioctl[]` and `standard_event[]` define ABI metadata; `wireless_send_event()` builds `IFLA_WIRELESS` rtnetlink payloads, including a `CONFIG_COMPAT` 32-bit layout; `wext_handle_ioctl()`/`compat_wext_handle_ioctl()` are the user entry points; `get_wireless_stats()` and `get_handler()` select either legacy `dev->wireless_handlers` or cfg80211 wext shims.
- Dependencies/integration: uses rtnetlink, per-net state (`net->wext_nlevents`), workqueue flushing, `ioctl_private_call()` from `wext-priv.c`, and cfg80211 WEXT glue when `CONFIG_CFG80211_WEXT` is enabled.
- Risks/study notes: heavy ABI-compat code around `iw_point` and event padding is easy to break; `IW_DESCR_FLAG_RESTRICT` intentionally suppresses sensitive payloads in events; cfg80211 WEXT path warns once and refuses MLO/`WIPHY_FLAG_DISABLE_WEXT`, showing this is legacy compatibility, not a first-class Wi-Fi path.

## `sources/bpf-next/net/wireless/wext-priv.c`
- Purpose: wrappers for private WEXT ioctls, including userspace buffer sizing/copying and compat translation.
- Important symbols/config: `iw_handler_get_private()` exports driver `private_args`; `get_priv_descr_and_size()` decides whether args fit inline in `iwreq` or need heap storage; `ioctl_private_call()` and `compat_private_call()` dispatch to handlers and apply `call_commit_handler()`.
- Dependencies/integration: depends on `dev->wireless_handlers->private_args`, WEXT private argument encoding (`IW_PRIV_*`), and the commit helper from `wext-core.c`.
- Risks/study notes: private ioctl ABI is driver-defined and fragile; size handling mixes fixed-size inline payloads with pointer-based `iw_point`, so descriptor correctness in drivers is critical.

## `sources/bpf-next/net/wireless/wext-proc.c`
- Purpose: implements `/proc/net/wireless`, a seq-file view of wireless stats.
- Important symbols/config: `wireless_seq_printf_stats()` formats `struct iw_statistics`; `wireless_dev_seq_show()` prints the header with `WIRELESS_EXT`; `wext_proc_init()`/`wext_proc_exit()` create and remove the proc entry per netns.
- Dependencies/integration: consumes `get_wireless_stats()` from `wext-core.c`; uses RTNL during seq iteration over net devices.
- Risks/study notes: it mutates `stats->qual.updated` to clear “updated” flags after reporting, so reads have stateful side effects.

## `sources/bpf-next/net/wireless/wext-sme.c`
- Purpose: cfg80211-managed-station WEXT compatibility layer for connect state, SSID/BSSID/channel settings, and a small MLME subset.
- Important symbols/config: `cfg80211_mgd_wext_connect()` assembles cached WEXT state into `cfg80211_connect()` arguments; `cfg80211_mgd_wext_siwfreq()`, `siwessid()`, `siwap()` update connect intent and disconnect/reconnect as needed; `cfg80211_wext_siwgenie()` manages custom IEs; `cfg80211_wext_siwmlme()` only supports deauth/disassoc.
- Dependencies/integration: tightly coupled to `struct wireless_dev::wext` fields, cfg80211 connect/disconnect APIs, and station mode (`NL80211_IFTYPE_STATION`) only.
- Risks/study notes: many operations reject `valid_links`/MLO-like state, matching the broader “WEXT is not for modern multi-link Wi-Fi” theme; reconnect side effects are immediate and stateful, so order of old WEXT ioctls matters.

## `sources/bpf-next/net/x25/Kconfig`
- Purpose: Kconfig entry for the X.25 packet layer.
- Important symbols/config: `CONFIG_X25` is tristate and documents dependency on LAPB and optional async/LAPB-over-Ethernet usage.
- Dependencies/integration: controls whether `net/x25` builds at all.
- Risks/study notes: help text makes clear this is old WAN protocol support with multiple external prerequisites not defined in this file.

## `sources/bpf-next/net/x25/Makefile`
- Purpose: build composition for the X.25 subsystem.
- Important symbols/config: `obj-$(CONFIG_X25) += x25.o`; `x25-y` aggregates protocol, routing, timers, proc, forwarding, and helpers; `sysctl_net_x25.o` is conditional on `CONFIG_SYSCTL`.
- Dependencies/integration: this file defines the module/object boundary and shows which C units make up the protocol implementation.
- Risks/study notes: `af_x25.o` is just one slice; most behavior is distributed across helper files listed here.

## `sources/bpf-next/net/x25/af_x25.c`
- Purpose: main AF_X25 socket-family implementation, including socket lifecycle, address conversion, connect/listen/accept/send/recv, ioctl handling, notifier registration, and module init/exit.
- Important symbols/config: global tunables `sysctl_x25_*`; socket registry `x25_list` with `x25_find_listener()`/`x25_find_socket()`; protocol ops `x25_proto_ops`; `x25_rx_call_request()` handles inbound call setup; `x25_ioctl()` exposes X.25-specific control plane; `compat_x25_ioctl()` mirrors it for 32-bit.
- Dependencies/integration: relies on routing (`x25_get_route()`), neighbor/link management, frame encode/decode helpers, timers, proc/sysctl init, and `ETH_P_X25` packet dispatch.
- Risks/study notes: only supports `init_net`; many paths manually manage references and locks across socket/neighbor/route objects; connection setup requires pre-bind (`SOCK_ZAPPED` check), so autobind is intentionally unsupported.

## `sources/bpf-next/net/x25/sysctl_net_x25.c`
- Purpose: `/proc/sys/net/x25` registration for protocol timers and forwarding control.
- Important symbols/config: exports timeout knobs for restart/call/reset/clear/ack-holdback and boolean-ish `x25_forward`; uses `proc_dointvec_minmax` with 1–300 second bounds for timers.
- Dependencies/integration: writes directly into global variables declared in `af_x25.c`.
- Risks/study notes: forwarding enable is unrestricted by bounds here; behavioral validation is left to consumers.

## `sources/bpf-next/net/x25/x25_dev.c`
- Purpose: adapts between network-device frames and X.25 socket/link processing.
- Important symbols/config: `x25_lapb_receive_frame()` copies inbound skb, resolves neighbor, interprets pseudo-interface byte (`X25_IFACE_*`), and dispatches to `x25_receive_data()`/link state transitions; `x25_send_frame()` and `x25_establish_link()` emit device-facing frames.
- Dependencies/integration: sits between `packet_type` registration in `af_x25.c` and socket/link code in `x25_in.c`, `x25_link.c`, `x25_forward.c`.
- Risks/study notes: frame ownership is subtle; receive path clones/copies skb before processing, and forwarding/unknown-frame cases decide whether the caller or callee frees it.

## `sources/bpf-next/net/x25/x25_facilities.c`
- Purpose: parse, create, negotiate, and clamp X.25 facilities fields.
- Important symbols/config: `x25_parse_facilities()` decodes class A/B/D facilities into `x25_facilities` and `x25_dte_facilities`; `x25_create_facilities()` serializes them; `x25_negotiate_facilities()` merges peer and local preferences; `x25_limit_facilities()` enforces link capability limits.
- Dependencies/integration: used during call setup/accept paths from `af_x25.c` and frame generation in `x25_subr.c`.
- Risks/study notes: parser is length-sensitive and rejects malformed DTE AE facilities; reverse charging negotiation is explicit and can reject calls.

## `sources/bpf-next/net/x25/x25_forward.c`
- Purpose: optional X.25 call/data forwarding table and forwarding path.
- Important symbols/config: `x25_forward_list`; `x25_forward_call()` creates forwarding entries keyed by LCI/device pair and clones the call request onward; `x25_forward_data()` forwards subsequent data; clear helpers remove state by LCI or device.
- Dependencies/integration: activated by `sysctl_x25_forward`; used from call-receive and generic receive paths.
- Risks/study notes: state is keyed only by `lci` plus device pair, so collision handling is defensive but simple; forwarding allocates persistent entries until clear or device teardown.

## `sources/bpf-next/net/x25/x25_in.c`
- Purpose: inbound X.25 packet-layer state machines and receive-side reassembly.
- Important symbols/config: `x25_queue_rx_frame()` reassembles M-bit fragments; `x25_state1_machine()` through `x25_state5_machine()` implement protocol states; `x25_process_rx_frame()` decodes and dispatches; `x25_backlog_rcv()` integrates with socket backlog.
- Dependencies/integration: depends on `x25_decode()`, timers, queue helpers, `x25_kick()`, and socket state from `af_x25.c`.
- Risks/study notes: reset-on-sequence-error behavior is aggressive; fragment reassembly bounds only up to `USHRT_MAX`; correctness depends on extended vs standard modulus handling.

## `sources/bpf-next/net/x25/x25_link.c`
- Purpose: X.25 link-neighbor management and restart/clear control-frame handling.
- Important symbols/config: global `x25_neigh_list`; T20 timer machinery; `x25_link_control()` processes restart/diagnostic frames; `x25_transmit_link()` queues or sends based on link state; `x25_link_device_up()/down()` create and remove neighbors; `x25_subscr_ioctl()` exposes per-device subscription settings.
- Dependencies/integration: driven by netdevice notifier events from `af_x25.c` and by device send/receive helpers in `x25_dev.c`.
- Risks/study notes: neighbor lifetime spans device refs, refcounts, and list membership; link restart handling can forcibly kill all virtual calls on a neighbor.

## `sources/bpf-next/net/x25/x25_out.c`
- Purpose: outbound data segmentation, transmit-window handling, and RR/RNR response generation.
- Important symbols/config: `x25_output()` fragments oversized payloads to negotiated packet size and queues skbs; `x25_kick()` enforces send window and clones queued frames into the wire path; `x25_send_iframe()` patches sequence numbers; `x25_enquiry_response()` sends RR/RNR based on receive-busy state.
- Dependencies/integration: works with `sk_write_queue`, `ack_queue`, link transmit, and sequence variables maintained by inbound/state-machine code.
- Risks/study notes: fragmentation depends on prebuilt headers already in skb; partial progress with `MSG_DONTWAIT` can return bytes sent and free the original skb, so caller-side expectations must match.

## `sources/bpf-next/net/x25/x25_proc.c`
- Purpose: procfs diagnostics for X.25 routes, sockets, and forwarding state.
- Important symbols/config: three seq-file views under `/proc/net/x25`: `route`, `socket`, `forward`; each has its own lock-aware seq ops.
- Dependencies/integration: reads global lists from route/socket/forward modules and only builds when `CONFIG_PROC_FS` is enabled.
- Risks/study notes: exposes live protocol internals like LCI, timers, queue sizes, and device bindings, useful for debugging state-machine issues.

## `sources/bpf-next/net/x25/x25_route.c`
- Purpose: route table management for X.25 address prefixes and ioctl control.
- Important symbols/config: global `x25_route_list`; `x25_add_route()`/`x25_del_route()` manage entries; `x25_get_route()` performs longest-significant-digits match; `x25_route_ioctl()` exposes add/delete via `SIOCADDRT`/`SIOCDELRT`.
- Dependencies/integration: used by connect and forwarding paths; tied to `ARPHRD_X25` devices in `init_net`.
- Risks/study notes: routes are stored as padded 15-digit strings plus `sigdigits`; matching is simple byte-prefix compare, so caller input normalization matters.

## `sources/bpf-next/net/x25/x25_subr.c`
- Purpose: shared protocol helpers for queue cleanup, ACK queue maintenance, frame construction, frame decoding, disconnect handling, and RX-buffer backpressure.
- Important symbols/config: `x25_write_internal()` builds control/call frames; `x25_decode()` classifies inbound frames and extracts sequence bits; `x25_disconnect()` tears down socket state; `x25_validate_nr()` and `x25_frames_acked()` maintain send-window bookkeeping.
- Dependencies/integration: foundational utility layer used by both inbound and outbound state machines.
- Risks/study notes: frame encode/decode branches on `neighbour->extended`; call user data is consumed/reset during call request/accept frame generation, so it behaves like a one-shot buffer.

## `sources/bpf-next/net/x25/x25_timer.c`
- Purpose: socket heartbeat and protocol timer implementation for X.25 states.
- Important symbols/config: heartbeat uses `sk->sk_timer`; protocol timer `x25->timer` multiplexes T2/T21/T22/T23; `x25_do_timer_expiry()` maps current state to actions.
- Dependencies/integration: timers drive retransmit/clear/disconnect behavior used by `af_x25.c`, `x25_in.c`, and `x25_subr.c`.
- Risks/study notes: timer meaning is state-dependent rather than type-tagged, so stale or unexpected state transitions would be dangerous; user-owned socket cases defer work instead of racing.

## `sources/bpf-next/net/xdp/Kconfig`
- Purpose: Kconfig for AF_XDP sockets and optional diagnostics.
- Important symbols/config: `CONFIG_XDP_SOCKETS` depends on `BPF_SYSCALL`; `CONFIG_XDP_SOCKETS_DIAG` depends on it and builds the `ss`/sock_diag monitoring interface.
- Dependencies/integration: gates the whole `net/xdp` subset here.
- Risks/study notes: no extra protocol dependencies are expressed here beyond BPF syscall support.

## `sources/bpf-next/net/xdp/Makefile`
- Purpose: build composition for AF_XDP and XDP UMEM support.
- Important symbols/config: `CONFIG_XDP_SOCKETS` builds `xsk.o`, `xdp_umem.o`, queue/map/pool code; `CONFIG_XDP_SOCKETS_DIAG` adds `xsk_diag.o`.
- Dependencies/integration: clarifies the AF_XDP split between socket core, queue ABI, UMEM, and BPF map support.
- Risks/study notes: `xskmap.o` is part of the core XDP sockets feature, not the optional diag layer.

## `sources/bpf-next/net/xdp/xdp_umem.c`
- Purpose: registration, page pinning, accounting, mapping, refcounting, and teardown of AF_XDP UMEM.
- Important symbols/config: `xdp_umem_reg()` validates `struct xdp_umem_reg` fields, flags, chunk sizing, headroom, metadata length, and pins long-term user pages; `xdp_umem_create()` allocates an ID via `ida`; `xdp_put_umem()` optionally defers destruction to workqueue context.
- Dependencies/integration: used by `xsk.c` socket option `XDP_UMEM_REG` and by `xsk_buff_pool.c` for pool creation/DMA mapping.
- Risks/study notes: strict validation around alignment, power-of-two chunking, metadata, and memlock accounting is critical because pinned long-term pages are expensive and security-sensitive.

## `sources/bpf-next/net/xdp/xdp_umem.h`
- Purpose: minimal UMEM public header for this subtree.
- Important symbols/config: exports `xdp_get_umem()`, `xdp_put_umem()`, and `xdp_umem_create()`.
- Dependencies/integration: includes `net/xdp_sock_drv.h` for `struct xdp_umem`.
- Risks/study notes: interface is intentionally narrow; most UMEM internals stay in the C file or external core headers.

## `sources/bpf-next/net/xdp/xsk.c`
- Purpose: main AF_XDP socket implementation: socket creation, bind, mmap/setup ABI, RX/TX wakeup rules, copy and zero-copy receive/transmit paths, shared UMEM handling, polling, cleanup, per-net tracking, and netdevice-notifier teardown.
- Important symbols/config: `xsk_bind()` wires socket queues, UMEM/pool ownership, shared-UMEM semantics, queue-id/device checks, and zero-copy/copy mode selection; `xsk_sendmsg()`/`xsk_recvmsg()` are wakeup triggers rather than payload I/O; `xsk_poll()` can drive TX in copy mode; `xsk_generic_rcv()`/`__xsk_map_redirect()` deliver packets into RX rings; `xsk_build_skb*()` constructs TX skbs from descriptors; `XDP_MAX_TX_SKB_BUDGET` and need-wakeup flags tune batching.
- Dependencies/integration: tied to XDP ring ABI, `xsk_queue.*`, `xsk_buff_pool.*`, UMEM, netdevice XSK ndo hooks, BPF redirect (`xskmap`), and per-net `net->xdp.list`.
- Risks/study notes: lifecycle and synchronization are intricate: mutexes, RCU, netdevice locks, workqueue teardown, shared-UMEM ownership, and destructor-based CQ completion all interact; user-visible “send/recv” mostly mean “kick the kernel/driver,” not copy application payload bytes.

## `sources/bpf-next/net/xdp/xsk.h`
- Purpose: local AF_XDP shared definitions.
- Important symbols/config: version-1 mmap offset structs for ABI compatibility; `struct xsk_map_node` tracks socket membership in XSKMAPs; helpers/prototypes for socket casting and queue/pool registration.
- Dependencies/integration: used across `xsk.c`, `xskmap.c`, and queue/pool code.
- Risks/study notes: the explicit v1 structs signal ongoing ABI extension without breaking older userspace.

## `sources/bpf-next/net/xdp/xsk_buff_pool.c`
- Purpose: buffer-pool creation, device assignment, DMA mapping, free-list management, RX buffer allocation, and deferred pool teardown for AF_XDP.
- Important symbols/config: `xp_create_and_assign_umem()` builds a pool over UMEM and queue objects; `xp_assign_dev()` negotiates copy vs zero-copy and calls driver `ndo_bpf(XDP_SETUP_XSK_POOL)`; `xp_alloc()`/`xp_alloc_batch()` source RX buffers from the fill ring and reuse lists; `xp_dma_map()`/`xp_dma_unmap()` maintain per-netdev DMA mappings reusable across shared pools.
- Dependencies/integration: central bridge between UMEM, socket queues, device queue registration, and driver DMA/zero-copy support.
- Risks/study notes: many invariants depend on chunk alignment, contiguous-page detection for unaligned mode, and correct device teardown ordering; copy-mode fallback is automatic unless zero-copy was forced.

## `sources/bpf-next/net/xdp/xsk_diag.c`
- Purpose: sock_diag exporter for AF_XDP sockets.
- Important symbols/config: `xsk_diag_fill()` emits info, ring config, UMEM info, meminfo, and stats based on `xdiag_show`; `xsk_diag_dump()` iterates `net->xdp.list`; registered via `sock_diag_register()`.
- Dependencies/integration: reads socket/pool/queue state under `xs->mutex` and the per-net XDP socket registry from `xsk.c`.
- Risks/study notes: skips sockets in `XSK_UNBOUND` state; payload sizing failures cancel the whole netlink message.

## `sources/bpf-next/net/xdp/xsk_queue.c`
- Purpose: queue object allocation and destruction for XDP rings.
- Important symbols/config: `xskq_create()` allocates `struct xsk_queue`, computes ring size depending on RX/TX vs UMEM ring layout, page-aligns, and `vmalloc_user()` maps it for mmap; `xskq_destroy()` frees it.
- Dependencies/integration: backing object for all AF_XDP producer/consumer rings.
- Risks/study notes: relies on power-of-two entry counts and size overflow avoidance before `PAGE_ALIGN()`.

## `sources/bpf-next/net/xdp/xsk_queue.h`
- Purpose: hot-path ring layout definitions and inline producer/consumer operations for AF_XDP.
- Important symbols/config: defines mmap-visible ring structs (`xdp_ring`, `xdp_rxtx_ring`, `xdp_umem_ring`) and `struct xsk_queue`; includes detailed memory-ordering commentary; inline APIs implement reserve/write/submit and peek/read/release for descriptors and UMEM addresses; descriptor validation (`xp_validate_desc()`) rejects invalid lengths, offsets, metadata, and scatter/gather misuse.
- Dependencies/integration: foundational for `xsk.c`, pool allocation paths, and driver-facing AF_XDP helpers.
- Risks/study notes: this file is the core ABI/concurrency contract; subtle acquire/release pairings and descriptor validation rules are easy regression points.

## `sources/bpf-next/net/xdp/xskmap.c`
- Purpose: BPF `XSKMAP` implementation for redirecting XDP frames to AF_XDP sockets.
- Important symbols/config: `xsk_map_alloc()` validates key/value sizes and flags; `xsk_map_update_elem()` installs an XDP socket from an fd and tracks reverse membership via `xsk_map_node`; `xsk_map_redirect()` delegates to `__bpf_xdp_redirect_map()`; `xsk_map_try_sock_delete()` removes dead sockets safely.
- Dependencies/integration: links BPF map operations with AF_XDP socket lifetime from `xsk.c`; uses RCU for fast lookup during redirect.
- Risks/study notes: update/delete paths must maintain both map entry state and per-socket backreferences; only sockets with an RX ring are accepted into the map.

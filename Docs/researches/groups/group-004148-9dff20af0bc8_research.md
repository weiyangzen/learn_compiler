## `sources/bpf-next/net/sunrpc/xprtrdma/xprt_rdma.h`
- Purpose: central private header for the SUNRPC RDMA client transport; it defines the transport’s core state objects, limits, inline helpers, and cross-file function contracts.
- Important symbols: `struct rpcrdma_ep` (CM/QP/PD/connection state), `rpcrdma_regbuf` (DMA-mapped registered buffer), `rpcrdma_rep`/`rpcrdma_req` (reply/request lifecycle state), `rpcrdma_mr` (on-demand memory registration metadata), `rpcrdma_buffer` (request/reply/sendctx/MR pools), `rpcrdma_xprt` (embeds `struct rpc_xprt` plus RDMA-specific state).
- Configuration/tunables: reconnect and idle timers (`RPCRDMA_*_TO`), batching limits (`RPCRDMA_MAX_RECV_BATCH`), header/data segment caps (`RPCRDMA_MAX_HDR_SEGS`, `RPCRDMA_MAX_*_SEGS`), and `CONFIG_SUNRPC_BACKCHANNEL` changing `RPCRDMA_BACKWARD_WRS`. Runtime knobs are declared as externs: `xprt_rdma_pad_optimize`, `xprt_rdma_memreg_strategy`, `xprt_rdma_max_inline_read`, `xprt_rdma_max_inline_write`.
- Dependencies: kernel RDMA CM/verbs APIs, SUNRPC core (`rpc_xprt`, `rpc_rqst`, XDR), and RPC/RDMA protocol headers. The prototypes explicitly split implementation across `verbs.c`, `frwr_ops.c`, `rpc_rdma.c`, `transport.c`, and optional `backchannel.c`.
- Integration role: this header is the ABI inside the xprtrdma subsystem; ownership, kref/list linkage, CQE embedding, DMA mapping state, and inline accessor helpers are all standardized here so the transport, marshal, and FRWR layers can cooperate.
- Risks/study notes: many structures embed async completion state and list nodes, so lifetime rules are critical; fixed caps trade safety for throughput; DMA-map helpers assume `rg_device != NULL` is the mapped-state oracle; backchannel capacity is compile-time sized, not dynamic.

## `sources/bpf-next/net/sunrpc/xprtsock.c`
- Purpose: client-side SUNRPC socket transport implementation for AF_LOCAL, UDP, TCP, TCP+TLS, plus TCP backchannel support.
- Important symbols: transport classes (`xs_local_transport`, `xs_udp_transport`, `xs_tcp_transport`, `xs_tcp_tls_transport`, `xs_bc_tcp_transport`), send paths (`xs_local_send_request`, `xs_udp_send_request`, `xs_tcp_send_request`), receive paths (`xs_read_stream*`, `xs_udp_data_receive`), connect/setup paths (`xs_*_setup_socket`, `xs_connect`), callback plumbing (`xs_data_ready`, `xs_tcp_state_change`, `xs_write_space`, `xs_error_report`), and per-transport `rpc_xprt_ops`.
- Configuration/tunables: sysctls/module params for UDP/TCP slot tables, reserved port range, and TCP FIN timeout; fixed reconnect/idle/TLS-handshake timeouts (`XS_*_TO`). `CONFIG_SUNRPC_BACKCHANNEL` and `CONFIG_SUNRPC_SWAP` gate substantial behavior.
- Dependencies: generic SUNRPC client core, socket/TCP/UDP stacks, kernel TLS/handshake support, net namespaces, tracepoints, and backchannel service-side types.
- Integration role: this is the default non-RDMA RPC transport backend. It wires `rpc_xprt` into kernel sockets, handles RPC record marking on streams, manages congestion/backoff, does address formatting for user-visible stats, and exposes transport registration entry points via `init_socket_xprt`/`cleanup_socket_xprt`.
- Risks: heavy concurrency around socket callbacks, workqueues, `recv_mutex`, and `xprt` state bits; partial stream sends force disconnect semantics; TLS adds a two-layer transport handoff and temporary `IGNORE_RECV` mode; reserved-port binding loops and source-port reuse behavior are subtle. Good study targets are `xs_read_stream`, `xs_tcp_setup_socket`, `xs_error_handle`, and the `rpc_xprt_ops` tables.

## `sources/bpf-next/net/switchdev/Kconfig`
- Purpose: defines `CONFIG_NET_SWITCHDEV`, the core build switch for switchdev support.
- Configuration: boolean option depends on `INET`; help text frames switchdev broadly as hardware offload glue for L2/L3 switching and flow-offload devices, including embedded/SR-IOV switch functions.
- Integration role: gates compilation of the switchdev core API used by drivers and bridge/LAG offload paths.
- Risks/study notes: despite being “switch” themed, the help text makes scope wider than Ethernet switching only; consumers should not assume purely L2 semantics.

## `sources/bpf-next/net/switchdev/Makefile`
- Purpose: builds the switchdev core.
- Configuration: unconditional `obj-y += switchdev.o` within this directory, so inclusion is controlled by the parent Kconfig selection rather than per-object conditions here.
- Integration role: indicates the subsystem’s implementation is concentrated in a single compilation unit.
- Study note: useful signal that public API breadth is larger than the file count suggests; most switchdev control flow lives in `switchdev.c`.

## `sources/bpf-next/net/switchdev/switchdev.c`
- Purpose: implements the switchdev core API: deferred execution queue, notifier chains, object/attribute dispatch, and helper walkers for bridge/LAG/foreign-device propagation.
- Important symbols: deferred queue machinery (`switchdev_deferred_*`), notifier APIs (`register_*`, `call_switchdev_*`), object/attr entry points (`switchdev_port_attr_set`, `switchdev_port_obj_add/del`), duplicate detection (`switchdev_port_obj_act_is_deferred`), and topology-aware helpers like `switchdev_handle_fdb_event_to_device` / `switchdev_handle_port_obj_*`.
- Dependencies: netdevice core, notifier infrastructure, RTNL locking, bridge/LAG topology helpers, and `net/switchdev.h` object/notification definitions.
- Integration role: drivers register notifiers and implement callbacks; bridge/VLAN/MDB/FDB events can then be replayed or propagated down to offloading devices, including stacked configurations and “foreign” bridge-neighbor cases.
- Risks: correctness depends heavily on RTNL being held where asserted; deferred items store copied object payload plus a held `net_device` reference, so struct size/equality logic must stay aligned with supported object types; unsupported object IDs currently hit `BUG()`. The user-facing error helper is unusually descriptive and worth studying for expected failure classes.

## `sources/bpf-next/net/sysctl_net.c`
- Purpose: provides the generic `/proc/sys/net` namespace-aware sysctl root and safe registration helpers for per-network-namespace sysctls.
- Important symbols: `net_sysctl_root`, `sysctl_pernet_ops`, `register_net_sysctl_sz`, and `ensure_safe_net_sysctl`.
- Configuration/dependencies: compiled under networking core; uses `current->nsproxy->net_ns`, capability checks against `CAP_NET_ADMIN`, and per-net `struct ctl_table_set`.
- Integration role: establishes the sysctl set for each netns, translates permissions/ownership into the namespace’s user namespace, and offers exported helpers used by networking subsystems to register per-net sysctls safely.
- Risks: `ensure_safe_net_sysctl` only hardens non-init netns registrations and mutates writable entries in place if they point at kernel/module global data; callers that accidentally share globals across namespaces may silently lose write permissions after a warning. Study this file before adding any per-net sysctl table.

## `sources/bpf-next/net/tipc/Kconfig`
- Purpose: top-level TIPC feature selection and optional media/crypto/diag feature flags.
- Configuration: `TIPC` is tristate and depends on `INET`; optional `TIPC_MEDIA_IB`, `TIPC_MEDIA_UDP` (default `y`, selects `NET_UDP_TUNNEL`), `TIPC_CRYPTO` (default `y`, selects AES/GCM crypto pieces), and `TIPC_DIAG` (default `y`).
- Integration role: controls which media backends and auxiliary interfaces are compiled into the TIPC stack.
- Risks/study notes: defaults mean UDP media and crypto are expected in common builds; code paths in later files are often `#ifdef CONFIG_TIPC_MEDIA_UDP` / `CONFIG_TIPC_CRYPTO` sensitive.

## `sources/bpf-next/net/tipc/Makefile`
- Purpose: assembles the TIPC module objects.
- Configuration: `tipc.o` is built from many subsystem objects; optional additions are gated by `CONFIG_TIPC_MEDIA_UDP`, `CONFIG_TIPC_MEDIA_IB`, `CONFIG_SYSCTL`, and `CONFIG_TIPC_CRYPTO`. `tipc_diag.o` is separately built under `CONFIG_TIPC_DIAG`.
- Integration role: shows the subsystem’s decomposition: bearer/link/node/socket/netlink/name-table/core/broadcast/media/crypto pieces are linked into one main module.
- Study note: `CFLAGS_trace.o += -I$(src)` suggests local trace header generation/include coupling.

## `sources/bpf-next/net/tipc/addr.c`
- Purpose: implements TIPC node identity/address utility routines.
- Important symbols: `tipc_in_scope` (legacy scope/domain matching), `tipc_set_node_id`, `tipc_set_node_addr`, and `tipc_nodeid2string`.
- Dependencies: `tipc_net(net)` state from `core.h`, address mask helpers from `addr.h`, and jiffies/hash helpers.
- Integration role: updates per-net namespace identity fields, derives a trial address, and formats node IDs for logs and management-facing strings.
- Risks: `tipc_set_node_addr` auto-derives a string node ID from numeric address only if no node ID exists; `tipc_nodeid2string` treats many printable characters as already-string input, otherwise hex-encodes raw bytes and trims trailing zeroes, so representation is intentionally lossy/normalized.

## `sources/bpf-next/net/tipc/addr.h`
- Purpose: declares TIPC address helpers and the internal `tipc_uaddr` layout used alongside `sockaddr_tipc`.
- Important symbols: `struct tipc_uaddr`, `tipc_uaddr()`, `tipc_uaddr_valid()`, and inline accessors like `tipc_own_addr`, `tipc_own_id`, `tipc_cluster_mask`, `tipc_scope2node`.
- Dependencies: UAPI TIPC types, net namespace access, and `struct tipc_net` from `core.h`.
- Integration role: shared address/identity vocabulary for the TIPC stack, especially socket/service address validation and node-local scope decisions.
- Risks/study notes: comment explicitly says `tipc_uaddr` must stay field-aligned and size-aligned with `sockaddr_tipc`; `tipc_uaddr_valid` only performs structural sanity checks, not semantic existence checks.

## `sources/bpf-next/net/tipc/bcast.c`
- Purpose: implements TIPC broadcast and multicast transmission policy, broadcast link peer management, receive-side ACK/sync handling, and multicast method switching between true broadcast and “replicast”.
- Important symbols: `struct tipc_bc_base`, `tipc_bcast_xmit`, `tipc_rcast_xmit`, `tipc_mcast_xmit`, `tipc_bcast_rcv`, `tipc_bcast_ack_rcv`, `tipc_bcast_sync_rcv`, plus bearer-destination counting and broadcast mode/ratio setters.
- Configuration/tunables: default/min broadcast window constants, runtime `sysctl_tipc_bc_retruni`, and method-selection state (`force_bcast`, `force_rcast`, `rc_ratio`, `bc_threshold`). `TIPC_MCAST_RBCTL` capability changes method re-evaluation behavior.
- Dependencies: TIPC link, bearer, socket, message, name-table, and net namespace state; many operations delegate to unseen `tipc_link_*` helpers.
- Integration role: this is the multicast fanout policy layer between sockets/messages and bearer/link transmit machinery. It also maintains the global broadcast send link and synchronizes method changes with dummy SYN messages.
- Risks: method switching is stateful and order-sensitive; bearer reachability counts can transiently differ from packet ack state by design; many paths depend on `tipc_bcast_lock`; packet cloning for multi-bearer or multi-destination send can fail under memory pressure. Study `tipc_bcast_select_xmit_method` and `tipc_mcast_filter_msg` closely.

## `sources/bpf-next/net/tipc/bcast.h`
- Purpose: public internal header for TIPC broadcast/multicast support.
- Important symbols: `struct tipc_nlist` (local/remote destination set), `struct tipc_mc_method` (sticky broadcast-vs-replicast decision plus deferred queue), broadcast mode constants, and exported broadcast/multicast APIs.
- Dependencies: `core.h`, `struct tipc_link`, `struct tipc_msg`, SKB queues, and `tipc_net(net)->bclock`/`bcl`.
- Integration role: exposes the lock helpers, sender-link accessor, node-list API, and broadcast control hooks used by other TIPC compilation units.
- Risks/study notes: `tipc_mc_method` caches prior method selection with expiry, so callers must preserve it across sends if they want ordering-friendly behavior.

## `sources/bpf-next/net/tipc/bearer.c`
- Purpose: manages TIPC bearers and media backends: media lookup, bearer enable/disable/reset, L2 attach/detach, packet TX/RX dispatch, device event handling, loopback tracing, and generic-netlink bearer/media management commands.
- Important symbols: `media_info_array`, `tipc_media_find`, `tipc_bearer_find`, `tipc_enable_bearer`, `bearer_disable`, `tipc_enable_l2_media`, `tipc_bearer_xmit*`, `tipc_l2_rcv_msg`, `tipc_l2_device_event`, and numerous `tipc_nl_*` handlers.
- Configuration/dependencies: conditional media backends (`udp_media_info`, `ib_media_info`) and crypto wrapping (`CONFIG_TIPC_CRYPTO`). Depends on netdevice notifiers, packet taps, discovery/monitor/node/netlink subsystems, and media-specific callbacks.
- Integration role: this is the abstraction layer between TIPC core/link logic and concrete media implementations. It owns bearer identity/priority/domain state, device binding, RX packet type registration, and userspace configuration via genetlink.
- Risks: enabling logic enforces at most three bearers and at most two at the same priority, with priority auto-adjustment; lifetime is mixed RTNL + RCU + refcount based; receive path trusts `dev->tipc_ptr` / `orig_dev->tipc_ptr`; many netlink setters mutate live bearer/media properties directly. Good study targets are `tipc_enable_bearer`, `tipc_disable_l2_media`, and notifier-driven reset/disable behavior.

## `sources/bpf-next/net/tipc/bearer.h`
- Purpose: declares media and bearer abstractions, constants, and exported control/tx APIs for the bearer layer.
- Important symbols: `struct tipc_media_addr`, `struct tipc_media` callback table, `struct tipc_bearer`, media type constants (`ETH`, `IB`, `UDP`), broadcast/replicast support markers, and the bearer/media/netlink function declarations.
- Dependencies: TIPC core/netlink/message headers, generic netlink, sk_buff, and netdevice concepts.
- Integration role: defines the contract media backends must implement and the state generic TIPC code can rely on for transmission, addressing, discovery, and configuration.
- Risks/study notes: comments explicitly split media-initialized fields from generic fields; `MAX_MEDIA` and `MAX_BEARERS` are small fixed ceilings; `tipc_mtu_bad()` enforces a protocol-specific lower bound equal to header requirements.

## `sources/bpf-next/net/tipc/core.c`
- Purpose: module entry/exit and per-network-namespace lifecycle for the TIPC stack.
- Important symbols: `tipc_init_net`, `tipc_exit_net`, `tipc_init`, `tipc_exit`, and global tunables `tipc_net_id`, `sysctl_tipc_rmem`.
- Configuration/dependencies: per-net ops, optional crypto startup/shutdown under `CONFIG_TIPC_CRYPTO`, sysctl registration, socket layer, topsrv, bearer setup, and netlink startup.
- Integration role: orchestrates initialization order for namespace state (`tipc_net`), name table, broadcast link, loopback packet tap, sockets, topology server, bearer notifier, and netlink interfaces; teardown mirrors that order carefully.
- Risks: multiple subsystems have cross-dependencies, so unwind order matters; `tipc_exit_net` waits for outstanding workqueue count after stopping subsystems; module init registers both pernet devices and pernet subsys hooks. This file is the best high-level map of stack startup dependencies visible in the prompt.

## `sources/bpf-next/net/tipc/core.h`
- Purpose: shared internal core header for global TIPC declarations, per-net namespace state, constants, and small utility helpers.
- Important symbols: `struct tipc_net` (node identity, node tables, bearer list, broadcast state, socket hash, name table, topsrv, crypto TX, work accounting), constants like `TIPC_MOD_VER`, `MAX_BEARERS`, `NODE_ID_LEN`, and helpers such as `tipc_net()`, `tipc_netid()`, sequence comparison helpers (`less_eq`, `more`, `less`), and `hash128to32`.
- Configuration/dependencies: pulls in kernel, networking, genetlink, netns, and optional crypto forward declarations; `CONFIG_SYSCTL` controls exported sysctl registration stubs.
- Integration role: this is the central shared state definition for the entire TIPC subsystem; nearly every other TIPC file depends on `struct tipc_net` layout and these helper accessors.
- Risks/study notes: `bearer_list` is sized `MAX_BEARERS + 1`, unlike many loops that iterate `MAX_BEARERS`; sequence helpers implement 16-bit wraparound ordering; `hash128to32` assumes 128-bit input stored as four big-endian words and falls back if XOR collapses to zero.

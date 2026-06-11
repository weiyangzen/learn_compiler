## `sources/bpf-next/net/tipc/socket.c`
Core TIPC socket implementation for `SOCK_STREAM`, `SOCK_SEQPACKET`, `SOCK_DGRAM`, and `SOCK_RDM`: it owns socket lifecycle, bind/connect/listen/accept/shutdown, send/receive paths, multicast/group routing, flow control, and netlink/socket-diagnostic export. The central state carrier is `struct tipc_sock`, whose `phdr`, `peer`, window counters, congestion lists, group pointer, and Nagle-related fields are mutated across protocol, timer, and user-facing paths.

Key integration points are TIPC name table, node/link transmit APIs, multicast/group helpers, generic socket wait/poll infrastructure, RCU/rhashtable socket lookup, and tracepoints. Main risks/study areas are concurrency and state transitions: backlog vs receive queue accounting via `dupl_rcvcnt`, wait/wakeup coupling via `tipc_wait_for_cond()` barriers, retransmit/probe timer behavior, subtle handling of partially read SKBs, and mode-dependent semantics when sockets are published, grouped, or in connection setup/teardown.

## `sources/bpf-next/net/tipc/socket.h`
Public internal header for the TIPC socket subsystem: it defines legacy/message-based flow-control constants, receive-buffer sizing limits, and the callable surface used by other TIPC components. The exported entry points show the subsystem boundaries clearly: receive fan-in (`tipc_sk_rcv`, `tipc_sk_mcast_rcv`), hash-table lifecycle, diagnostics/netlink dumping, bind helpers, tracing overload checks, and socket importance control.

Its configuration significance is mostly constant-level: `FLOWCTL_MSG_WIN`, `FLOWCTL_MSG_LIM`, `FLOWCTL_BLK_SZ`, and `RCVBUF_*` shape buffer/window behavior used in `socket.c`. Study note: this header is the quickest map of which socket functionality is consumed externally and which invariants other TIPC files rely on.

## `sources/bpf-next/net/tipc/subscr.c`
Implements topology/name-table subscription objects and event delivery for the TIPC topology server. Main symbols are `tipc_sub_subscribe()`, `tipc_sub_unsubscribe()`, `tipc_sub_report_overlap()`, the overlap test, timer-based timeout handling, and kref-based lifetime management.

Dependencies are the name table and topology server queueing (`tipc_nametbl_subscribe*`, `tipc_topsrv_queue_evt()`), plus endian-conversion helpers defined in `subscr.h`. Risks/study notes: event emission is guarded by `sub->lock` and `inactive`, but correctness depends on consistent timeout/unsubscribe races and on filter interpretation (`TIPC_SUB_PORTS`, scope bits) matching legacy user-endian subscription formats.

## `sources/bpf-next/net/tipc/subscr.h`
Declares the subscription object layout and the API used by the topology service and name table. The most important ABI-relevant pieces are `struct tipc_subscription` and the `tipc_sub_read`, `tipc_sub_write`, and `tipc_evt_write` macros, which encode legacy host/user endianness detection from `filter` bits.

Integration is with `topsrv.h`, name-table subscription lists, and per-net topology server init/exit hooks. Main risk is that the byte-swap convention is implicit and fragile: any caller mis-setting `filter` can corrupt interpreted ranges, timeout, or event payload fields.

## `sources/bpf-next/net/tipc/sysctl.c`
Registers the TIPC sysctl table under `net/tipc`, exposing runtime knobs for receive memory, named-message timeout, socket trace filter tuple, optional crypto limits, and broadcast retransmit-unicast behavior. The file is small but important because it binds global variables like `sysctl_tipc_rmem` and `sysctl_tipc_sk_filter` to stable procfs/sysctl ABI.

Dependencies are `core.h`, `trace.h`, `crypto.h`, `bcast.h`, and the kernel sysctl framework. Study note: most validation is delegated to generic handlers (`proc_dointvec_minmax`, `proc_doulongvec_minmax`), so semantic correctness of these knobs lives elsewhere.

## `sources/bpf-next/net/tipc/topsrv.c`
Implements the in-kernel TIPC topology server: listener creation, accept loop, per-connection object management, subscription receive/send workqueues, kernel-originated subscriptions, and event fanout back to sockets or looped-back kernel ports. Main data structures are `struct tipc_topsrv`, `struct tipc_conn`, and queued `outqueue_entry`, with ID allocation via `idr` and work serialization via ordered workqueues.

It depends on the subscription layer, TIPC sockets, address/message helpers, and socket callback hooks (`sk_user_data`, `sk_data_ready`, `sk_write_space`). Risks/study areas are lifetime and refcount handling under concurrent close/send/receive, manual module refcount adjustments around the listener socket, and the split between user-socket delivery and kernel loopback delivery in `tipc_topsrv_kern_evt()`.

## `sources/bpf-next/net/tipc/topsrv.h`
Small internal header defining topology-server-facing filter bits and the minimal event/subscription API used elsewhere. `TIPC_SUB_CLUSTER_SCOPE`, `TIPC_SUB_NODE_SCOPE`, and `TIPC_SUB_NO_STATUS` are the notable flags, while `tipc_topsrv_queue_evt()` and kernel subscribe/unsubscribe helpers define the integration boundary.

Its main role is to keep topology service policy decoupled from socket and name-table code. Study note: this file matters mostly because these flag values participate in user-visible subscription semantics and event filtering.

## `sources/bpf-next/net/tipc/trace.c`
Provides the concrete dump helpers used by TIPC tracepoints: `tipc_skb_dump()` and `tipc_list_dump()`, plus the global `sysctl_tipc_sk_filter` tuple that gates socket trace emission. The helpers serialize message headers, socket-buffer metadata, and queue snapshots into bounded text buffers sized by constants from `trace.h`.

Dependencies are the TIPC message accessor API and skb internals. Risks/study notes: output is intentionally lossy/summary-style, so trace interpretation depends on knowing which fields are included for each `msg_user` class; `sysctl_tipc_sk_filter` also couples observability behavior back into runtime sysctl configuration.

## `sources/bpf-next/net/tipc/trace.h`
Defines the TIPC tracepoint taxonomy, dump-size constants, symbolic pretty-printers, and event classes for SKBs, lists, sockets, links, nodes, FSMs, and L2 device events. Important integration pieces are the exported dump helpers, `tipc_sk_filtering()`, and the `DECLARE_EVENT_CLASS` / `DEFINE_EVENT*` blocks that bind TIPC runtime state to the kernel tracing ABI.

It depends on multiple subsystem headers (`core.h`, `link.h`, `socket.h`, `node.h`) because traces span the whole TIPC stack. Main study notes are the conditional socket trace filtering and the fact that trace payload shape is effectively ABI-like for tooling, even though it is compile-time macro code.

## `sources/bpf-next/net/tipc/udp_media.c`
Implements the UDP bearer backend for TIPC: translating media addresses, creating/binding UDP tunnel sockets, sending unicast/multicast/replicast traffic, learning remote peers, receiving encapsulated TIPC frames, and exporting bearer configuration via netlink. Core objects are `udp_media_addr`, `udp_replicast`, and `udp_bearer`, with key entry points `tipc_udp_enable()`, `tipc_udp_disable()`, `tipc_udp_send_msg()`, and netlink helpers.

Dependencies include UDP tunnel infrastructure, IPv4/IPv6 routing and multicast APIs, TIPC bearer/media abstractions, and TIPC receive dispatch. Risks/study areas are address-family branching, multicast vs replicast behavior, route/dst cache lifetime, RCU cleanup of replicast peers, node-ID autoconfiguration from local IPv6 bytes, and the receive path’s reliance on `sk_user_data` plus `synchronize_net()` during teardown.

## `sources/bpf-next/net/tipc/udp_media.h`
Header for the UDP bearer backend, exposing netlink helpers and a small MTU validator. The notable logic is `tipc_udp_mtu_bad()`, which enforces enough room for TIPC plus IP/UDP headers and emits a warning on invalid configuration.

Its role is narrow but configuration-relevant because bearer creation code elsewhere can reject MTUs based on this inline helper. Study note: the header is compiled only under `CONFIG_TIPC_MEDIA_UDP`, so callers must already be guarded by feature selection.

## `sources/bpf-next/net/tls/Kconfig`
Kconfig for the kernel TLS subsystem. It defines `CONFIG_TLS` plus optional `TLS_DEVICE` hardware offload and `TLS_TOE` TCP-bypass offload, with dependencies on `INET` and crypto/networking helper symbols.

This file is the build-time feature gate for everything in `net/tls/`. Study note: `TLS_DEVICE` selects extra skb/socket helpers needed by NIC offload, while `TLS_TOE` is explicitly documented as legacy and semantically incompatible with normal Linux networking expectations.

## `sources/bpf-next/net/tls/Makefile`
Build recipe for the TLS subsystem. `obj-$(CONFIG_TLS)` builds `tls.o` from the common software pieces, then conditionally appends `tls_toe.o` and the device-offload pair `tls_device.o` / `tls_device_fallback.o`.

The main configuration implication is that trace support gets `CFLAGS_trace.o := -I$(src)`, and offload files do not exist in the binary unless their Kconfig symbols are enabled. Study note: this file is the quickest confirmation of which source units are mandatory core TLS versus optional offload extensions.

## `sources/bpf-next/net/tls/tls.h`
Primary internal TLS header: it defines cipher descriptors, record layout helpers, inline sequence/IV/AAD manipulation, TLS statistics macros, and the internal API surface spanning procfs, software TLS, device offload, strparser, and record pushing. Important symbols are `struct tls_cipher_desc`, `struct tls_rec`, the `tls_cipher_desc[]` table contract, and helpers like `tls_advance_record_sn()`, `tls_fill_prepend()`, and `tls_make_aad()` that encode protocol-critical wire formatting.

Dependencies are external kernel TLS UAPI/protocol headers plus many implementation units in `net/tls/`. Main risks/study areas are cryptographic-format correctness and version/cipher branching: sequence arithmetic, TLS 1.2 vs 1.3 header/nonce handling, CHACHA20 special cases, and the many `#ifdef CONFIG_TLS_DEVICE` stubs that alter behavior depending on build configuration.

## `sources/bpf-next/net/tls/tls_device.c`
Implements NIC TLS offload orchestration for TX and RX: attaching contexts to devices, maintaining per-record metadata for retransmit/resync, integrating with socket destruction, handling `NETDEV_DOWN`, and coordinating fallback when hardware offload degrades. Key objects are the global offload lists/locks, `tls_offload_context_tx/rx`, record tracking via `records_list`, and lifecycle functions such as `tls_set_device_offload()`, `tls_set_device_offload_rx()`, `tls_device_sk_destruct()`, and `tls_device_down()`.

Dependencies span TCP internals, netdevice notifiers, TLS core context/state, and device driver callbacks in `tlsdev_ops`. Risks/study notes: this is heavily concurrency-sensitive code with mixed RCU, spinlocks, rwsems, workqueues, and refcounts; the most important areas are offload attach/detach ordering, `NETDEV_DOWN` degradation semantics, record-sequence resync logic, and correctness of freeing contexts only after all in-flight packet and driver references are impossible.

## `sources/bpf-next/net/tls/tls_device_fallback.c`
Implements software re-encryption fallback for packets that cannot be transmitted through the intended TLS offload device, plus initialization of the fallback AEAD context. The main path is `tls_sw_fallback()`, which reconstructs the relevant TLS record fragments from offload metadata, re-encrypts them with `tls_enc_skb()`, adjusts checksums/header ownership, and returns a replacement skb.

Dependencies are TLS core helpers from `tls.h`, scatterwalk/AEAD crypto APIs, skb fragment accounting, and TX record lookup from the offload context. Risks/study areas are record reconstruction correctness under retransmit/partial overlap, careful skb ownership and `sk_wmem_alloc` adjustments in `complete_skb()`, and the assumption that the tracked record list and TCP sequence mapping stay aligned enough to reproduce ciphertext exactly when the offload path is bypassed.

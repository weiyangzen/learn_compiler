## `sources/bpf-next/net/sunrpc/svcsock.c`
Purpose: server-side SUNRPC socket transport implementation for UDP and TCP, including listener setup, recv/send paths, socket callback wiring, buffer sizing, and optional TLS handshake handling on TCP.

Important symbols/configuration:
- `svc_udp_ops` / `svc_tcp_ops`, `svc_udp_class` / `svc_tcp_class`: transport vtables and registration metadata consumed by `svc_reg_xprt_class`.
- `svc_setup_socket`, `svc_create_socket`, `svc_addsock`: entry points that bind kernel sockets into `svc_sock` / `svc_xprt`.
- UDP path: `svc_udp_recvfrom`, `svc_udp_sendto`, ancillary packet info via `svc_set_cmsg_data`, `svc_udp_get_dest_address*`.
- TCP path: `svc_tcp_recvfrom`, `svc_tcp_sendto`, record-marker parsing via `svc_tcp_read_marker`, fragment persistence via `svc_tcp_save_pages` / `svc_tcp_restore_pages`.
- TLS hooks: `svc_tcp_handshake`, `svc_tcp_handshake_done`, `svc_tcp_sock_process_cmsg`, `svc_tcp_sock_recv_cmsg`.
- Socket callbacks: `svc_data_ready`, `svc_write_space`, `svc_tcp_listen_data_ready`, `svc_tcp_state_change`.

Dependencies/integration role:
- Sits between kernel sockets (`sock_recvmsg`, `kernel_accept`, `kernel_bind`, `kernel_listen`) and SUNRPC service core (`svc_xprt_enqueue`, `svc_xprt_received`, `svc_xprt_deferred_close`, `svc_register`).
- Uses XDR buffer/page helpers (`xdr_buf_to_bvec`, `rq_pages`, `rq_bvec`) and backchannel lookup via `xprt_lookup_rqst`.
- Integrates with kernel TLS (`tls_server_hello_x509`, `tls_get_record_type`, `tls_handshake_cancel`) and tracing (`trace_svcsock_*`, `trace_svc_tls_*`).

Risks:
- Heavy callback/state coupling around `sk_user_data`, barriers (`wmb`/`rmb`), and flag bits means races are a primary correctness risk.
- TCP partial-fragment state (`sk_tcplen`, `sk_datalen`, `sk_pages`) is subtle; leaks or double-frees would likely surface during close/error paths.
- UDP fast path sometimes uses skb data in place and sometimes copies; lifetime depends on `rq_xprt_ctxt`.
- TLS alert/cmsg handling can suppress records or convert them into disconnect/`-EAGAIN`, so handshake/data ordering matters.

Study notes:
- Read `svc_setup_socket` first, then trace per-protocol init (`svc_udp_init`, `svc_tcp_init`) and recv/send vtables.
- For TCP, track state transitions through marker read -> page restore -> payload read -> callback-reply fast path.
- For teardown, compare `svc_sock_detach`, `svc_tcp_sock_detach`, and `svc_sock_free`.

## `sources/bpf-next/net/sunrpc/sysctl.c`
Purpose: optional `CONFIG_SUNRPC_DEBUG` sysctl interface exposing SUNRPC debug flags and a read-only transport dump.

Important symbols/configuration:
- Exported globals: `rpc_debug`, `nfs_debug`, `nfsd_debug`, `nlm_debug`.
- `proc_dodebug`: custom parser/formatter for hex debug masks; writing `rpc_debug` also calls `rpc_show_tasks(&init_net)`.
- `proc_do_xprt`: returns `svc_print_xprts()` output through sysctl.
- `debug_table`, `rpc_register_sysctl`, `rpc_unregister_sysctl`: sysctl registration lifecycle under `/proc/sys/sunrpc`.

Dependencies/integration role:
- Depends on SUNRPC debug/task infrastructure and service transport reporting (`svc_print_xprts`).
- Only compiled when `CONFIG_SUNRPC_DEBUG` is enabled.

Risks:
- Hand-rolled parsing uses `simple_strtol` and whitespace checks; malformed user input returns `-EINVAL`.
- `transports` output is capped by a fixed 256-byte local buffer.

Study notes:
- This file is control-plane only; no transport logic here.
- `rpc_debug` write side effect is easy to miss and is likely intended for live debugging.

## `sources/bpf-next/net/sunrpc/sysfs.c`
Purpose: creates SUNRPC sysfs topology for RPC clients, transport switches, and individual transports, and provides attributes for inspection and limited runtime mutation.

Important symbols/configuration:
- Top-level objects: `rpc_sunrpc_kset`, `rpc_sunrpc_client_kobj`, `rpc_sunrpc_xprt_switch_kobj`.
- Attribute groups:
- Client: `rpc_version`, `program`, `max_connect`.
- Transport: `dstaddr`, `srcaddr`, `xprtsec`, `xprt_info`, `xprt_state`, `del_xprt`.
- Transport switch: `xprt_switch_info`, `add_xprt`.
- Mutation handlers:
- `rpc_sysfs_xprt_dstaddr_store`: rewrites destination address string/address and forces disconnect.
- `rpc_sysfs_xprt_state_change`: toggles `offline`/`online`/`remove`.
- `rpc_sysfs_xprt_del_xprt`: unconditional offline+delete for non-main xprts.

Dependencies/integration role:
- Wraps `rpc_clnt`, `rpc_xprt`, and `rpc_xprt_switch` lifetimes in kobjects and namespace-aware sysfs types.
- Calls transport-layer helpers such as `xprt_force_disconnect`, `xprt_set_offline_locked`, `xprt_delete_locked`, `rpc_xprt_switch_add_xprt`, `xprt_create_transport`.
- Namespaces objects via `net_ns_type_operations`.

Risks:
- Sysfs store paths directly mutate live transport state and must take `XPRT_LOCKED`; wrong sequencing could race with normal xprt activity.
- `dstaddr_store` swaps RCU-protected address strings and reparses socket addresses; parse failure handling is thin after string replacement.
- Many show methods return `"<closed>"`/`"<not a socket>"`; callers must not assume stable object liveness.

Study notes:
- The file is both observability and admin surface; focus on store handlers for behavior changes.
- `rpc_sysfs_*_setup` / `*_destroy` map object lifetimes back to transport/client creation and teardown.

## `sources/bpf-next/net/sunrpc/sysfs.h`
Purpose: minimal declarations for the SUNRPC sysfs wrapper objects and public setup/teardown helpers.

Important symbols/configuration:
- `struct rpc_sysfs_xprt_switch`: embeds `kobject`, owning `net`, `rpc_xprt_switch`, and a representative `rpc_xprt`.
- `struct rpc_sysfs_xprt`: embeds `kobject`, backing `rpc_xprt`, and parent `rpc_xprt_switch`.
- Public APIs: `rpc_sysfs_init/exit`, client/xprt-switch/xprt setup and destroy helpers.

Dependencies/integration role:
- Shared header between core transport code and sysfs implementation.
- Binds sysfs object types to `rpc_xprt_switch` and `rpc_xprt` lifecycle.

Risks:
- Header exposes only part of the object model; client wrapper struct is intentionally opaque here.
- Signature `rpc_sysfs_xprt_switch_destroy(struct rpc_xprt *xprt)` is notable because implementation takes `struct rpc_xprt_switch *`; worth checking for prototype drift in surrounding tree.

Study notes:
- Best read together with `sysfs.c`; by itself it mostly establishes ownership boundaries and public hooks.

## `sources/bpf-next/net/sunrpc/timer.c`
Purpose: RTT/RTO estimator for unreliable datagram RPC transports, implementing a Jacobson/Karels-style smoothed RTT and variance model.

Important symbols/configuration:
- Constants: `RPC_RTO_MAX`, `RPC_RTO_INIT`, `RPC_RTO_MIN`.
- `rpc_init_rtt`: initializes per-timer-class `srtt`, `sdrtt`, `ntimeouts`, and base `timeo`.
- `rpc_update_rtt`: updates smoothed RTT and deviation for timer classes `1..4`.
- `rpc_calc_rto`: returns `srtt/8 + sdrtt` capped at `RPC_RTO_MAX`, or base `timeo` for timer `0`.

Dependencies/integration role:
- Consumed by client transport timeout logic in `xprt.c`.
- Only relevant for datagram-style retry behavior; comment explicitly says not for stream transports.

Risks:
- Timer index `0` is treated specially and bypasses estimator updates.
- RTT updates ignore negative samples and coerce zero to one jiffy; low-resolution timing can distort very short RPCs.

Study notes:
- Small file, but central to retransmit timing semantics.
- Cross-read with `xprt_wait_for_reply_request_rtt` and `xprt_adjust_timeout`.

## `sources/bpf-next/net/sunrpc/xdr.c`
Purpose: core XDR buffer/stream implementation for SUNRPC: encoding, decoding, page-backed buffer manipulation, subsegment extraction, and scatter/gather conversion.

Important symbols/configuration:
- Encoding helpers: `xdr_encode_netobj`, `xdr_encode_opaque[_fixed]`, `xdr_encode_string`, `xdr_write_pages`.
- Buffer plumbing: `xdr_buf_to_bvec`, `xdr_inline_pages`, `xdr_buf_subsegment`, `xdr_process_buf`, `xdr_buf_trim`.
- Stream lifecycle: `xdr_init_encode`, `xdr_reserve_space`, `xdr_reserve_space_vec`, `xdr_truncate_encode`; `xdr_init_decode`, `xdr_inline_decode`, `xdr_finish_decode`.
- Buffer surgery: `xdr_shrink_bufhead`, `xdr_shrink_pagelen`, `xdr_stream_move_subsegment`, `xdr_stream_zero`.
- Page copy/shift internals: `_copy_to_pages`, `_copy_from_pages`, `_shift_data_left_pages`, `_shift_data_right_pages`.
- Array/auth helpers: `xdr_decode_array2`, `xdr_encode_array2`, `xdr_stream_decode_opaque_auth`, `xdr_stream_encode_opaque_auth`.

Dependencies/integration role:
- Shared substrate for client and server transports, including zero-copy/page-based paths.
- Converts `xdr_buf` layouts into `bio_vec` for socket send paths and into scatterlists for crypto/checksum-like actors.
- Emits tracepoints on overflow/alignment issues.

Risks:
- This file is highly stateful; correctness depends on synchronized updates of `buf->len`, `buf->buflen`, `head/page/tail` lengths, and stream cursor state.
- Cross-page encode/decode uses scratch buffers and transient pointer validity; misuse by callers can corrupt encoded streams.
- Sparse-page fill path (`XDRBUF_SPARSE_PAGES`) is non-obvious and worth validating separately.

Study notes:
- Start with `struct xdr_buf` mental model: head kvec + pages + tail kvec.
- Then trace two flows:
- Encode path: `xdr_init_encode` -> `xdr_reserve_space` / `xdr_write_pages`.
- Decode path: `xdr_init_decode` -> `xdr_inline_decode` / `xdr_read_pages`.
- The shift helpers explain how alignment and page/tail reshaping works.

## `sources/bpf-next/net/sunrpc/xprt.c`
Purpose: generic RPC client transport core: transport registration, request slot allocation, send/receive queueing, reply matching by XID, timeout/congestion handling, connect/disconnect orchestration, and transport object lifetime.

Important symbols/configuration:
- Transport registry: `xprt_register_transport`, `xprt_unregister_transport`, `xprt_find_transport_ident`, internal `xprt_class_find_by_*`.
- Write serialization: `xprt_reserve_xprt[_cong]`, `xprt_release_xprt[_cong]`, `xprt_lock_write`, `xprt_release_write`.
- Congestion control: `xprt_request_get_cong`, `xprt_adjust_cwnd`, `xprt_clear_congestion_window_wait`.
- Receive matching: `xprt_lookup_rqst`, RB-tree helpers `xprt_request_rb_*`, pinning helpers `xprt_pin_rqst` / `xprt_unpin_rqst`.
- Transmit/receive queues: `xprt_request_enqueue_transmit`, `xprt_request_enqueue_receive`, `xprt_transmit`, dequeue helpers.
- Request slots: `xprt_alloc_slot`, `xprt_free_slot`, dynamic slot allocation.
- Timeouts/disconnect: `xprt_adjust_timeout`, `xprt_connect`, `xprt_force_disconnect`, `xprt_conditional_disconnect`, `xprt_disconnect_done`, autodisconnect timer/workqueue.
- Object lifecycle: `xprt_alloc`, `xprt_create_transport`, `xprt_destroy`, `xprt_get` / `xprt_put`.

Dependencies/integration role:
- Central client-side coordination layer under per-transport ops (`send_request`, `connect`, `close`, `prepare_request`, `wait_for_reply_request`, etc.).
- Uses `timer.c` RTT helpers, sysfs registration/destruction hooks, backchannel helpers, and SUNRPC task/wait-queue infrastructure.
- Supplies transport state and queue metrics that sysfs exposes.

Risks:
- Many concurrent state machines interact: `XPRT_LOCKED`, `XPRT_WRITE_SPACE`, `XPRT_CLOSE_WAIT`, `XPRT_CONNECTING`, RB-tree receive queue, and list-based transmit/backlog queues.
- Request pinning around receive processing is subtle; dequeue paths must wait for pins to drain.
- Disconnect/autoclose paths intentionally reuse the send lock; incorrect ordering would deadlock or miss wakeups.

Study notes:
- Read in layers:
- registration/object setup,
- request slot lifecycle,
- send path (`enqueue_transmit` -> `prepare_transmit` -> `xprt_transmit`),
- receive path (`enqueue_receive` -> `xprt_lookup_rqst` -> `xprt_complete_rqst`),
- timeout/disconnect logic.
- `xprt_request_transmit` is the best single function for call-send semantics.

## `sources/bpf-next/net/sunrpc/xprtmultipath.c`
Purpose: manages `rpc_xprt_switch`, a collection of transports used for multipath/failover, plus iterator policies for singular, round-robin, list-all, and offline traversal.

Important symbols/configuration:
- Switch membership: `rpc_xprt_switch_add_xprt`, `rpc_xprt_switch_remove_xprt`, internal locked variants.
- Switch allocation/lifetime: `xprt_switch_alloc`, `xprt_switch_get`, `xprt_switch_put`, `xprt_switch_free`.
- Main-xprt lookup: `rpc_xprt_switch_get_main_xprt`.
- Iterator API: `xprt_iter_init`, `xprt_iter_init_listall`, `xprt_iter_init_listoffline`, `xprt_iter_get_next`, `xprt_iter_destroy`.
- Policy ops tables: `rpc_xprt_iter_singular`, `rpc_xprt_iter_roundrobin`, `rpc_xprt_iter_listall`, `rpc_xprt_iter_listoffline`.
- Selection helpers: `xprt_switch_find_next_entry_roundrobin`, address dedupe via `rpc_xprt_switch_has_addr`.

Dependencies/integration role:
- Built on top of `rpc_xprt` refs/state bits and integrates with sysfs setup/destruction for switches and member transports.
- Used by higher-level client logic to choose an active transport and by sysfs admin paths to inspect/remove secondary xprts.

Risks:
- Iteration is RCU-based with refcount acquisition retries; cursor validity is intentionally weak without `xprt_get`.
- Counters `xps_nxprts`, `xps_nactive`, `xps_nunique_destaddr_xprts` are partly lock-protected and partly read locklessly.
- Round-robin policy is queue-length-aware, not strict cycling.

Study notes:
- Separate “membership/lifetime” from “selection policy”.
- The round-robin chooser biases toward transports whose queue length is at or below average, which is the key behavioral detail.

## `sources/bpf-next/net/sunrpc/xprtrdma/Makefile`
Purpose: Kbuild composition for the `rpcrdma` module.

Important symbols/configuration:
- Built when `CONFIG_SUNRPC_XPRT_RDMA=y/m`: `obj-$(CONFIG_SUNRPC_XPRT_RDMA) += rpcrdma.o`.
- Core object list in `rpcrdma-y`: client transport, verbs/MR ops, server-side RDMA pieces, module init.
- `backchannel.o` included only under `CONFIG_SUNRPC_BACKCHANNEL`.

Dependencies/integration role:
- Declares that client and server RPC-over-RDMA code ship in one module.
- Feature split shows backchannel support is optional at build time.

Risks:
- Object order is mostly link order, but composition hints at tight coupling between client/server RDMA code in one binary.

Study notes:
- Useful as an index for RDMA subsystem surface area in this subset.

## `sources/bpf-next/net/sunrpc/xprtrdma/backchannel.c`
Purpose: RPC/RDMA backchannel support for reverse-direction RPCs, including request preallocation, receive-call handling, and reply marshalling/sending.

Important symbols/configuration:
- Setup/capacity: `xprt_rdma_bc_setup`, `xprt_rdma_bc_maxpayload`, `xprt_rdma_bc_max_slots`.
- Reply path: `rpcrdma_bc_marshal_reply`, `xprt_rdma_bc_send_reply`.
- Resource management: `xprt_rdma_bc_destroy`, `xprt_rdma_bc_free_rqst`, `rpcrdma_bc_rqst_get`.
- Receive path: `rpcrdma_bc_receive_call` builds `rq_rcv_buf` directly from receive buffer and enqueues via `xprt_enqueue_bc_request`.

Dependencies/integration role:
- Bridges RDMA transport internals (`rpcrdma_req`, `rpcrdma_rep`, `frwr_send`) with generic backchannel RPC request handling.
- Uses client transport congestion credits and request refs (`xprt_request_get_cong`, `xprt_put`).

Risks:
- Backchannel resource caps are enforced with `RPCRDMA_BACKWARD_WRS`; overflow forces disconnect.
- Receive buffer ownership is delicate: `req->rl_reply` pins the RDMA reply buffer until upper-layer completion.
- `xprt_rdma_bc_send_reply` treats marshal/send failures as reconnect-worthy in some cases and permanent in others.

Study notes:
- Trace one backchannel request lifecycle:
- RDMA receive -> `rpcrdma_bc_receive_call` -> upper layer decode/service -> `xprt_rdma_bc_send_reply` -> `xprt_rdma_bc_free_rqst`.

## `sources/bpf-next/net/sunrpc/xprtrdma/frwr_ops.c`
Purpose: Fast Registration Work Request (FRWR) memory-registration backend for RPC/RDMA, covering MR lifecycle, device capability sizing, map/send/unmap flows, and special write-pad MR setup.

Important symbols/configuration:
- MR lifecycle: `frwr_mr_init`, `frwr_mr_release`, `frwr_reset`, `frwr_mr_put`, `frwr_mr_unmap`.
- Capability setup: `frwr_query_device` computes FR depth, max requests, WR counts, MR type (`IB_MR_TYPE_MEM_REG` vs `IB_MR_TYPE_SG_GAPS`).
- Mapping: `frwr_map` turns XDR head/pages/tail into SGEs and prepares `IB_WR_REG_MR`.
- Sending: `frwr_send` chains FRWR register WRs ahead of the SEND WR.
- Invalidation: `frwr_unmap_sync`, `frwr_unmap_async`, completion handlers `frwr_wc_*`, remote invalidation handling `frwr_reminv`.
- Special case: `frwr_wp_create` registers a write-padding MR.

Dependencies/integration role:
- Tied closely to `rpcrdma_req`, `rpcrdma_ep`, and InfiniBand verbs (`ib_alloc_mr`, `ib_map_mr_sg`, `ib_post_send`, `ib_dereg_mr`).
- Supplies the low-level zero-copy data movement and fencing guarantees required by RPC/RDMA send/reply paths.

Risks:
- Ordering assumptions are critical: register WRs must precede SEND, invalidate WRs must fully fence remote access before buffer reuse.
- Error recovery intentionally forces disconnect because flushed/in-flight MRs are not trusted after transport failure.
- `frwr_map` behavior changes materially depending on SG-gap support; large payloads may be split across multiple MRs.

Study notes:
- Best read as three flows:
- setup (`frwr_query_device`, `frwr_mr_init`),
- outbound map/send (`frwr_map`, `frwr_send`),
- completion/unmap (`frwr_unmap_*`, `frwr_wc_*`).
- Comments are unusually valuable here; they explain transport recovery assumptions.

## `sources/bpf-next/net/sunrpc/xprtrdma/ib_client.c`
Purpose: registers an `ib_client` to track RDMA device add/remove events and fan out device-removal notifications to rpcrdma users.

Important symbols/configuration:
- Per-device state: `struct rpcrdma_device` with `kref`, removal flag, `xarray` of notification registrations, and completion.
- Public API: `rpcrdma_rn_register`, `rpcrdma_rn_unregister`.
- IB client callbacks: `rpcrdma_add_one`, `rpcrdma_remove_one`.
- Module lifecycle helpers: `rpcrdma_ib_client_register`, `rpcrdma_ib_client_unregister`.

Dependencies/integration role:
- Uses `ib_set_client_data` / `ib_get_client_data` to hang rpcrdma-private state off each `ib_device`.
- Notifications carry `struct rpcrdma_notification` callbacks used elsewhere to unwind hardware-dependent resources before device removal completes.

Risks:
- Removal path sets `RPCRDMA_RD_F_REMOVING`, invokes all callbacks, then waits for outstanding registrants via `kref`; leaks or missed unregisters would stall teardown.
- Registration fails once removal has started, returning `-ENETUNREACH`.

Study notes:
- This is infrastructure, not data-path code.
- The core invariant is: device removal must not finish until all registered transport users have acknowledged and dropped refs.

## `sources/bpf-next/net/sunrpc/xprtrdma/module.c`
Purpose: `rpcrdma` module init/exit glue, sequencing IB client registration with server and client RDMA transport initialization.

Important symbols/configuration:
- Module metadata: aliases `svcrdma`, `xprtrdma`, `rpcrdma6`.
- `rpc_rdma_init`: registers IB client, then `svc_rdma_init`, then `xprt_rdma_init`, with staged unwinding on failure.
- `rpc_rdma_cleanup`: reverse-order teardown via `xprt_rdma_cleanup`, `svc_rdma_cleanup`, `rpcrdma_ib_client_unregister`.

Dependencies/integration role:
- Integration point joining client RPC/RDMA and server svc_rdma subsystems into a single loadable module.

Risks:
- Ordering is deliberate: IB client must exist before subsystems needing device callbacks; cleanup reverses that.
- Minimal code, but failures here decide whether partial init is safely unwound.

Study notes:
- Read this last; it mainly confirms subsystem startup order and module aliases.

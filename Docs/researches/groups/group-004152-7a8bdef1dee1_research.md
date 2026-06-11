## `sources/bpf-next/net/tls/tls_main.c`
- Purpose: top-level kTLS ULP registration and socket integration layer. It defines cipher descriptors, builds per-family/per-config `struct proto` / `proto_ops` variants, owns TLS getsockopt/setsockopt dispatch, and manages `tls_context` lifecycle.
- Important symbols/config: `tls_cipher_desc[]` maps TLS cipher IDs to layout/algorithm metadata; `CHECK_CIPHER_DESC`/`CIPHER_DESC*` enforce ABI/layout assumptions for crypto-info structs. `tls_prots` and `tls_proto_ops` are indexed by IPv4/IPv6 and TX/RX config (`TLS_BASE`, `TLS_SW`, `TLS_HW`, `TLS_HW_RECORD`).
- Dependencies: relies on TCP ULP hooks (`tcp_register_ulp`), socket proto replacement (`sk->sk_prot`, `sk->sk_socket->ops`), software TLS helpers in `tls_sw.c`, device offload helpers, TOE helpers, and per-net proc stats in `tls_proc.c`.
- Integration role: `tls_init()` attaches a `tls_context` only to established TCP sockets, `do_tls_setsockopt_conf()` selects HW or SW offload per direction, and `tls_sk_proto_close()` unwinds per-direction resources before restoring the original TCP proto.
- Risks: heavy concurrency surface around RCU (`icsk_ulp_data`), callback replacement (`sk_write_space`), and partial-record state. Rekey is limited to TLS 1.3 and rejects version/cipher changes. Multiple paths must preserve stats symmetry and resource release ordering.
- Study notes: trace the main state machine through `tls_ctx_create()` -> `do_tls_setsockopt_conf()` -> `update_sk_prot()` -> `tls_sk_proto_close()`. The getsockopt/setsockopt code is the user-visible control-plane contract.

## `sources/bpf-next/net/tls/tls_proc.c`
- Purpose: exports per-network-namespace TLS SNMP-like counters through `/proc/net/tls_stat`.
- Important symbols/config: `tls_mib_list[]` enumerates TLS current/offload/rekey/decrypt counters; code is compiled only with `CONFIG_PROC_FS`.
- Dependencies: uses `net->mib.tls_statistics`, `snmp_get_cpu_field_batch_cnt()`, and is initialized from `tls_main.c` via `tls_proc_init()`/`tls_proc_fini()`.
- Integration role: read-only observability surface for the counters incremented across TLS SW/HW paths.
- Risks: minimal logic, but proc creation failure aborts TLS per-net setup.
- Study notes: useful as a compact map of which runtime events the TLS subsystem considers important enough to count.

## `sources/bpf-next/net/tls/tls_strp.c`
- Purpose: TLS record stream-parser glue over TCP receive queues. It assembles record boundaries, switches between direct queue view and copy mode, and notifies TLS RX when a full record is ready.
- Important symbols/config: `tls_strparser`, `strp->anchor`, `msg_ready`, `copy_mode`, `mixed_decrypted`; workqueue `tls_strp_wq`; entry points `tls_strp_data_ready()`, `tls_strp_msg_load()`, `tls_strp_msg_done()`.
- Dependencies: uses TCP queue inspection (`tcp_inq`, `tcp_recv_skb`, `tcp_read_sock`, `tcp_read_done`), TLS header sizing via `tls_rx_msg_size()`, and RX completion callback `tls_rx_msg_ready()`.
- Integration role: sits between raw TCP skb delivery and TLS decryption in `tls_sw.c`; it guarantees that RX code sees one full TLS record at a time, even when queue layout or device-decryption state is inconvenient.
- Risks: ownership transitions are subtle. Copy mode, detached message handling, and async work scheduling must preserve skb/page lifetimes and decrypted/not-decrypted consistency. Queue-shape validation (`tls_strp_check_queue_ok`) is a correctness gate.
- Study notes: start from `tls_strp_check_rcv()` and compare the fast path (`tls_strp_load_anchor_with_queue`) against fallback copy paths (`tls_strp_read_copy`, `tls_strp_copyin_skb`).

## `sources/bpf-next/net/tls/tls_sw.c`
- Purpose: software TLS data path implementation for TX encryption, RX decryption, record framing, zero-copy/splice support, and BPF sockmap interaction.
- Important symbols/config: TX centers on `tls_sw_sendmsg_locked()`, `tls_push_record()`, `tls_do_encryption()`, async completion `tls_encrypt_done()`, and `struct tls_rec`. RX centers on `tls_sw_recvmsg()`, `tls_rx_one_record()`, `tls_decrypt_sg()`, `tls_decrypt_sw()`, and `tls_decrypt_device()`. `init_prot_info()` derives protocol sizes from `tls_crypto_info`.
- Dependencies: crypto AEAD API, `strparser` output from `tls_strp.c`, socket memory accounting, BPF psock verdict APIs, device-offload helpers, and control-plane setup from `tls_main.c`.
- Integration role: this is the bulk data-plane engine used when SW TLS is selected, with fallbacks and mixed interaction for hardware-decrypted RX and hardware TX offload decisions made earlier.
- Risks: highest-complexity file in the set. Async crypto completion, partial records, SG cloning/splitting, TLS 1.3 padding/content-type handling, and BPF redirection/drop paths all manipulate ownership and accounting. Error paths often convert crypto/data corruption into socket error state.
- Study notes: separate TX and RX when reading. For TX: follow `tls_sw_sendmsg()` -> open record assembly -> encryption -> `tls_tx_records()`. For RX: follow `tls_sw_recvmsg()` -> `tls_rx_rec_wait()` -> `tls_rx_one_record()` -> copy/zc handling -> `rx_list`.

## `sources/bpf-next/net/tls/tls_toe.c`
- Purpose: integrates TLS TOE-style full hardware record offload devices into the TLS ULP.
- Important symbols/config: global `device_list`, `tls_toe_bypass()`, `tls_toe_hash()`, `tls_toe_unhash()`, and custom destructor `tls_toe_sk_destruct()`.
- Dependencies: `struct tls_toe_device` callbacks from `<net/tls_toe.h>`, `tls_ctx_create()`, and proto hooks installed in `tls_main.c` under `CONFIG_TLS_TOE`.
- Integration role: early-bypass path in `tls_init()`; if a TOE device claims the socket, both TX and RX config become `TLS_HW_RECORD` and normal SW/HW setup is skipped.
- Risks: device list iteration uses spinlock plus `kref` handoff; destructor replacement must restore/finalize context exactly once. Hash/unhash errors trigger cleanup across all registered devices.
- Study notes: this is a narrow extension seam, not the main kTLS path. Read together with `build_protos()` entries for `TLS_HW_RECORD`.

## `sources/bpf-next/net/tls/trace.c`
- Purpose: tracepoint instantiation unit for TLS trace events.
- Important symbols/config: defines `CREATE_TRACE_POINTS` before including `trace.h`; skipped under `__CHECKER__`.
- Dependencies: Linux tracepoint infrastructure and event definitions in `trace.h`.
- Integration role: provides the compiled tracepoint symbols used by TLS device/offload instrumentation.
- Risks: none beyond normal trace header/include pattern requirements.
- Study notes: the file is intentionally tiny; the real ABI surface is in `trace.h`.

## `sources/bpf-next/net/tls/trace.h`
- Purpose: declares TLS trace events for device offload setup, decryption, and resync flows.
- Important symbols/config: `TRACE_SYSTEM tls`; events include `tls_device_offload_set`, `tls_device_decrypted`, `tls_device_rx_resync_send`, `tls_device_rx_resync_nh_schedule`, `tls_device_rx_resync_nh_delay`, `tls_device_tx_resync_req`, `tls_device_tx_resync_send`.
- Dependencies: tracepoint macros, `struct sock`, and `get_unaligned_be64()` for record-number extraction.
- Integration role: observability ABI for runtime tracing of hardware TLS/device interactions.
- Risks: trace field layouts become tooling-visible; record numbers are interpreted as big-endian 64-bit values from byte arrays.
- Study notes: useful for understanding which state transitions matter in device-offload debugging, even though the event call sites are outside this header.

## `sources/bpf-next/net/unix/Kconfig`
- Purpose: build-time feature switches for AF_UNIX sockets and optional extras.
- Important symbols/config: `CONFIG_UNIX` enables the subsystem; `CONFIG_AF_UNIX_OOB` enables MSG_OOB support; `CONFIG_UNIX_DIAG` enables the monitoring interface used by `ss`.
- Dependencies: `AF_UNIX_OOB` and `UNIX_DIAG` both depend on `UNIX`.
- Integration role: gates compilation of the `net/unix` codepaths and optional diagnostic features.
- Risks: enabling/disabling `AF_UNIX_OOB` changes protocol behavior and conditionally compiled code in `af_unix.c`.
- Study notes: this file defines the feature matrix that explains many `#ifdef` branches in the AF_UNIX sources.

## `sources/bpf-next/net/unix/Makefile`
- Purpose: object composition for the AF_UNIX subsystem.
- Important symbols/config: `unix-y := af_unix.o garbage.o`; optional additions `sysctl_net_unix.o` under `CONFIG_SYSCTL`, `unix_bpf.o` under `CONFIG_BPF_SYSCALL`; `unix_diag.o` built from `diag.o` under `CONFIG_UNIX_DIAG`.
- Dependencies: directly mirrors `Kconfig` options.
- Integration role: shows the subsystem split between core socket logic, SCM-rights GC, sysctl, BPF integration, and diagnostics.
- Risks: none at runtime; useful for identifying translation-unit boundaries.
- Study notes: treat it as the map of which files form the core AF_UNIX module versus optional add-ons.

## `sources/bpf-next/net/unix/af_unix.c`
- Purpose: main AF_UNIX socket implementation for stream, datagram, and seqpacket sockets, including bind/connect/accept/send/recv/poll/ioctl/proc iteration and credential/SCM handling.
- Important symbols/config: protocol ops tables (`unix_stream_ops`, `unix_dgram_ops`, `unix_seqpacket_ops`), protos (`unix_dgram_proto`, `unix_stream_proto`), socket tables/hashes, bind helpers (`unix_bind_bsd`, `unix_bind_abstract`, `unix_autobind`), connect paths (`unix_dgram_connect`, `unix_stream_connect`), and core send/recv implementations.
- Dependencies: VFS/path lookup for pathname sockets, SCM and fd-passing support, BPF cgroup hooks, optional OOB support, procfs, per-net registration, and GC hooks from `garbage.c`.
- Integration role: the subsystem’s central implementation. Other `net/unix` files extend it with GC, sysctl, diag, and BPF proto swapping.
- Risks: extremely concurrency-heavy. Hash table locks, per-socket state locks, receive-queue locks, refcounting, and peer wake relays all interact. SCM_RIGHTS passing and delayed GC introduce nontrivial lifetime graphs. Many behavior branches depend on socket type and compile-time options.
- Study notes: read by concern, not top-to-bottom. Start with creation/registration, then bind/connect, then per-type send/recv, then shutdown/poll/ioctl. The comments around locking and historical behavior are unusually informative.

## `sources/bpf-next/net/unix/af_unix.h`
- Purpose: internal AF_UNIX declarations shared across translation units.
- Important symbols/config: hash constants, `struct unix_skb_parms` plus `UNIXCB(skb)` accessor, GC interfaces (`unix_add_edges`, `unix_del_edges`, etc.), sysctl helpers, BPF recvmsg/proto-update declarations, and exported proto symbols under `CONFIG_BPF_SYSCALL`.
- Dependencies: SCM/file-passing structures, `struct net`, and optional BPF/sysctl builds.
- Integration role: ties together core AF_UNIX code, GC, sysctl, diag, and BPF integration.
- Risks: `unix_skb_parms` must fit in `skb->cb`; that layout is enforced in `af_unix_init()`.
- Study notes: small file, but it defines the key per-skb metadata model used throughout AF_UNIX.

## `sources/bpf-next/net/unix/diag.c`
- Purpose: SOCK_DIAG handler for AF_UNIX sockets.
- Important symbols/config: dump helpers for name/VFS/peer/icons/rqlen/uid; `unix_diag_dump()` for table walks; `unix_diag_get_exact()` for inode-based lookup; registered as `sock_diag_handler` for `AF_UNIX`.
- Dependencies: AF_UNIX hash tables and helper APIs (`unix_inq_len`, `unix_outq_len`, `unix_peer_get`), netlink/SOCK_DIAG infrastructure, and user namespace UID munging.
- Integration role: user-visible monitoring/control-plane endpoint used by diagnostic tools.
- Risks: iterates socket tables under bucket locks and may retry message sizing for exact lookups. Field visibility depends on `udiag_show` bits and current socket state.
- Study notes: pairs naturally with `/proc/net/unix` support in `af_unix.c`; this file is the structured netlink version.

## `sources/bpf-next/net/unix/garbage.c`
- Purpose: garbage collector for AF_UNIX SCM_RIGHTS cycles, tracking inflight Unix-socket file descriptors as a directed graph and collecting dead strongly connected components.
- Important symbols/config: graph types `unix_vertex`/`unix_edge`, global `unix_gc_lock`, graph state machine (`UNIX_GRAPH_*`), edge maintenance (`unix_add_edges`, `unix_del_edges`), Tarjan-style SCC walkers (`unix_walk_scc`, `unix_walk_scc_fast`), and deferred work `unix_gc_work`.
- Dependencies: `scm_fp_list`, Unix receive queues, listener/embryo relationships, file refcounts, and all fd-passing hooks in `af_unix.c`.
- Integration role: correctness backstop for cyclic fd passing; it prevents leaked sockets/files when Unix sockets reference each other via queued SCM_RIGHTS.
- Risks: sophisticated algorithm with concurrency compromises. `MSG_PEEK` can invalidate refcount-based deadness checks, handled via `unix_peek_seq`. Listener embryonic sockets are modeled specially. Misordered edge updates would corrupt GC reachability.
- Study notes: focus first on the high-level model: inflight fd transfer builds a graph, SCCs whose only refs are internal are collectible. Then map that model onto `unix_add_edges()` / `unix_destroy_fpl()` call sites.

## `sources/bpf-next/net/unix/sysctl_net_unix.c`
- Purpose: per-netns sysctl registration for AF_UNIX tuning.
- Important symbols/config: single knob `max_dgram_qlen` exposed under `net/unix/max_dgram_qlen`; separate table duplication for non-init namespaces.
- Dependencies: `register_net_sysctl_sz()`, `net->unx.sysctl_max_dgram_qlen`, and `CONFIG_SYSCTL`.
- Integration role: runtime configuration source for datagram receive-queue backlog defaults used in socket creation.
- Risks: registration failure aborts per-net AF_UNIX init; non-init nets allocate a copied ctl table and must free it on unregister.
- Study notes: small but explains where `sk->sk_max_ack_backlog` default comes from in `unix_create1()`.

## `sources/bpf-next/net/unix/unix_bpf.c`
- Purpose: AF_UNIX sockmap/BPF integration, mainly custom `recvmsg` handling for psock queues and dynamic proto replacement.
- Important symbols/config: `unix_bpf_recvmsg()`, `unix_msg_wait_data()`, saved/rebuilt proto instances (`unix_dgram_bpf_prot`, `unix_stream_bpf_prot`), and update hooks `unix_dgram_bpf_update_proto()` / `unix_stream_bpf_update_proto()`.
- Dependencies: `sk_psock`, `sk_msg_recvmsg`, `sock_map_close`, `sock_map_unhash`, and the base AF_UNIX protos declared in `af_unix.c`.
- Integration role: when a Unix socket is attached to sockmap/psock infrastructure, this file swaps in BPF-aware proto methods without rewriting the main AF_UNIX implementation.
- Risks: proto swapping must be idempotent and reversible; stream mode keeps a held peer reference in `psock->sk_pair`. Queue arbitration between normal skb receive queues and psock ingress queues is subtle.
- Study notes: compare this to the TLS proto-rebuild pattern in `tls_main.c`; both subsystems wrap existing `struct proto` implementations rather than branching inside every call site.

## `sources/bpf-next/net/vmw_vsock/Kconfig`
- Purpose: build-time configuration for the VSOCK subsystem and transports.
- Important symbols/config: `CONFIG_VSOCKETS`, `CONFIG_VSOCKETS_DIAG`, transport modules `VSOCKETS_LOOPBACK`, `VMWARE_VMCI_VSOCKETS`, `VIRTIO_VSOCKETS`, `VIRTIO_VSOCKETS_COMMON`, `HYPERV_VSOCKETS`.
- Dependencies: each transport depends on `VSOCKETS` plus its platform bus (`VMWARE_VMCI`, `VIRTIO`, `HYPERV_VMBUS`); loopback and virtio select `VIRTIO_VSOCKETS_COMMON`.
- Integration role: documents the transport-pluggable structure of PF_VSOCK even though no implementation files are shown here.
- Risks: transport availability is entirely config-dependent; `VSOCKETS_DIAG` defaults on and exposes monitoring.
- Study notes: in this work item it serves mainly as a configuration boundary reference, not an implementation surface.

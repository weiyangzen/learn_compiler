## `sources/bpf-next/net/smc/smc_pnet.c`
- Purpose: implements SMC PNET management and lookup. It exposes a generic-netlink family (`smc_pnet_nl_family`) for `GET/ADD/DEL/FLUSH`, stores per-netns table entries in `struct smc_pnetentry`, and tracks live netdevice references plus user-assigned PNETIDs for IB and SMC-D devices.
- Important symbols/dependencies: `smc_pnet_policy`, `smc_pnet_enter()`, `smc_pnet_add_eth()`, `smc_pnet_add_ib()`, `smc_pnet_remove_by_pnetid()`, the netdevice notifier, and lookup helpers such as `smc_pnet_find_roce_resource()` / `smc_pnet_find_ism_resource()`. It depends on per-net SMC state (`smc_net_id`), RDMA/IB device lists, SMC-D device lists, and hardware PNETID lookup via `smc_pnetid_by_dev_port()`.
- Integration/risk/study notes: init-net is special: IB/SMC-D user mappings are only applied in `init_net`, while non-init namespaces only manage ETH mappings. Base-device resolution (`__pnet_find_base_ndev`) walks only one lower-device path and uses the first device in stacked/bonded setups. Matching treats NUL and `_S` as terminators, so trailing sentinel semantics matter when comparing hardware vs table PNETIDs.

## `sources/bpf-next/net/smc/smc_pnet.h`
- Purpose: public PNET interface for other SMC components.
- Important symbols/configuration: `struct smc_pnettable`, `struct smc_pnetids_ndev`, `struct smc_pnetids_ndev_entry`, and the inline `smc_pnetid_by_dev_port()` wrapper, which compiles to `pnet_id_by_dev_port()` only when `CONFIG_HAVE_PNETID` is enabled.
- Integration/risk/study notes: this header is the coupling point between link/resource selection and netns setup/teardown (`smc_pnet_net_init/exit`). Callers must tolerate `-ENOENT` when hardware PNET support is absent.

## `sources/bpf-next/net/smc/smc_rx.c`
- Purpose: SMC receive-side data path from RMBE to userspace or splice pipe. It wakes readers, copies or splices ring-buffer data, updates consumer cursors, and handles urgent data semantics.
- Important symbols/dependencies: `smc_rx_recvmsg()`, `smc_rx_wait()`, `smc_rx_update_consumer()`, `smc_rx_splice()`, and the pipe ops `smc_pipe_ops`. It depends on cursor helpers, CDC state (`local_tx_ctrl.cons`, urgent state), `smc_tx_consumer_update()`, and socket wakeup/poll infrastructure.
- Integration/risk/study notes: the code mixes ring-buffer wrap handling, `MSG_PEEK`, urgent-byte skipping, and splice lifetime accounting (`splice_pending`). Correctness relies on atomic counters plus memory barriers around `bytes_to_rcv`; splice release updates the consumer later, so reads are intentionally blocked while `splice_pending` is non-zero.

## `sources/bpf-next/net/smc/smc_rx.h`
- Purpose: receive-path API surface for SMC sockets.
- Important symbols: `smc_rx_init()`, `smc_rx_recvmsg()`, `smc_rx_wait()`, and inline `smc_rx_data_available()` which derives readable bytes from `conn->bytes_to_rcv`.
- Integration/risk/study notes: this header is thin, but the inline helper is part of wait/read predicates throughout `smc_rx.c`; negative results are possible after subtracting peeked bytes, so callers treat it as a signed readiness test.

## `sources/bpf-next/net/smc/smc_stats.c`
- Purpose: allocates per-net statistics state and exposes aggregated SMC stats over generic netlink.
- Important symbols/dependencies: `smc_stats_init()/exit()`, `smc_nl_get_stats()`, `smc_nl_get_fback_stats()`, and the nested-attribute builders `smc_nl_fill_stats_*()`. It depends on `net->smc.smc_stats`, `net->smc.fback_rsn`, `smc_gen_nl_family`, and the dump context in `smc_netlink.h`.
- Integration/risk/study notes: stats aggregation sums the whole `struct smc_stats` as a `u64` array, so layout assumptions matter. Dump functions often return `skb->len` even on partial/error paths, which matches netlink dump style but makes failures appear as truncated output rather than explicit errno to callers.

## `sources/bpf-next/net/smc/smc_stats.h`
- Purpose: defines SMC statistics structures and the macro layer used by hot paths to update percpu counters cheaply.
- Important symbols/configuration: bucket enums `SMC_BUF_*`, structs `smc_stats[_tech|_rmbcnt|_memsize|_rsn]`, and macros such as `SMC_STAT_TX_PAYLOAD`, `SMC_STAT_RX_PAYLOAD`, `SMC_STAT_RMB_SIZE`, `SMC_STAT_INC`, `SMC_STAT_CLNT_SUCC_INC`, and `SMC_STAT_SERV_SUCC_INC`. Buffer-size bucketing is derived from `fls/fls64` over 8K-based shifts.
- Integration/risk/study notes: most macros infer transport type from `!smc->conn.lnk` (SMC-D vs SMC-R), so that invariant is shared across the subsystem. These are write-side only helpers; they assume `net->smc.smc_stats` has already been allocated and are unsafe before per-net init or after teardown.

## `sources/bpf-next/net/smc/smc_sysctl.c`
- Purpose: registers per-net sysctls for SMC tuning and optionally manages an inheritable BPF-backed handshake control object.
- Important symbols/configuration: `smc_table[]` exposes knobs such as `autocorking_size`, `smcr_buf_type`, `wmem/rmem`, link/connection caps, and max WR counts. Under `CONFIG_SMC_HS_CTRL_BPF`, `proc_smc_hs_ctrl()` and `smc_net_replace_smc_hs_ctrl()` swap `net->smc.hs_ctrl` with module refcounting.
- Integration/risk/study notes: non-init namespaces get a `kmemdup()` of the ctl table and each `.data` pointer is offset from `init_net` to the target `net`, so the table layout must stay structurally parallel to `struct net::smc`. Init defaults are written after registration, and BPF control inheritance is conditional on `SMC_HS_CTRL_FLAG_INHERITABLE`.

## `sources/bpf-next/net/smc/smc_sysctl.h`
- Purpose: public sysctl init/exit declarations with `CONFIG_SYSCTL` stubs.
- Important symbols/configuration: real prototypes when sysctl support is enabled; otherwise inline fallbacks seed a subset of defaults (`autocorking`, link/conn caps, WR counts).
- Integration/risk/study notes: the stub path does not mirror every field that full `smc_sysctl_net_init()` initializes, so any code relying on other defaults must ensure they are set elsewhere.

## `sources/bpf-next/net/smc/smc_tracepoint.c`
- Purpose: tracepoint definition unit for SMC.
- Important symbols: `CREATE_TRACE_POINTS` instantiates the events declared in `smc_tracepoint.h`, and `EXPORT_TRACEPOINT_SYMBOL()` makes `smc_switch_to_fallback`, `smc_tx_sendmsg`, `smc_rx_recvmsg`, and `smcr_link_down` visible to trace consumers/modules.
- Integration/risk/study notes: no logic here beyond symbol export; the interesting semantics live in the header definitions.

## `sources/bpf-next/net/smc/smc_tracepoint.h`
- Purpose: declares SMC trace events for fallback decisions, send/receive payloads, and link-down reporting.
- Important symbols/dependencies: `TRACE_EVENT(smc_switch_to_fallback)`, event class `smc_msg_event`, derived events `smc_tx_sendmsg` / `smc_rx_recvmsg`, and `TRACE_EVENT(smcr_link_down)`. Payloads include socket/link pointers, `net_cookie`, lengths, device names, and call-site pointers.
- Integration/risk/study notes: `smc_msg_event` dereferences `smc->conn.lnk->ibname`, so the trace definition assumes a non-NULL `lnk`. That is worth checking against SMC-D call sites, because other files in this subset use `!smc->conn.lnk` as a valid state.

## `sources/bpf-next/net/smc/smc_tx.c`
- Purpose: SMC transmit path. Producer side copies userspace data into the circular send buffer; consumer side pushes that data via RDMA or ISM and sends CDC updates.
- Important symbols/dependencies: producer logic in `smc_tx_sendmsg()`, `smc_tx_wait()`, `smc_tx_should_cork()`, and autocork helpers; consumer logic in `smc_tx_rdma_writes()`, `smcr_tx_sndbuf_nonempty()`, `smcd_tx_sndbuf_nonempty()`, `smc_tx_pending()`, and `smc_tx_consumer_update()`. It depends heavily on CDC, WR allocation, link state, peer RMBE window tracking, and SMC stats/tracepoints.
- Integration/risk/study notes: concurrency is split across sock lock, `send_lock`, atomics, and delayed work. Window accounting relies on paired barriers around `sndbuf_space` and `peer_rmbe_space`. Urgent-data handling (`urg_tx_pend` / producer flags) is interleaved with corking, so the control path is easy to regress if buffer or CDC sequencing changes.

## `sources/bpf-next/net/smc/smc_tx.h`
- Purpose: transmit-path API and one inline helper.
- Important symbols: `smc_tx_prepared_sends()` computes prepared-but-unsent bytes from cursors; the header also exports wakeup, workqueue, sendmsg, consumer-update, and ISM-write entry points.
- Integration/risk/study notes: the inline helper is central to “is there queued send work?” checks, so cursor integrity in the core structures directly affects flow control.

## `sources/bpf-next/net/smc/smc_wr.c`
- Purpose: low-level RDMA work-request engine for SMC control traffic and RDMA writes. It manages TX/RX CQ processing, pending-send bookkeeping, DMA mappings, and per-link WR memory.
- Important symbols/dependencies: TX path helpers `smc_wr_tx_get_free_slot()`, `smc_wr_tx_send[_wait]()`, `smc_wr_reg_send()`, CQ handlers/tasklets, and RX registration/demux via `smc_wr_rx_register_handler()` plus `smc_wr_rx_demultiplex()`. It depends on IB verbs, per-link arrays/buffers, tasklets, percpu refs, and link teardown (`smcr_link_down_cond_sched()`).
- Integration/risk/study notes: pending TX lookup is a linear scan by `wr_id`, with a separate special case for the v2 large-buffer slot. RX demux assumes the handler hash is fully populated before traffic starts and then remains immutable. Allocation/free and CQ-drain paths are tightly coupled to link lifetime; timeout paths intentionally force link-down to recover from stuck hardware queues.

## `sources/bpf-next/net/smc/smc_wr.h`
- Purpose: WR-layer public types, constants, inline helpers, and function declarations.
- Important symbols/configuration: `SMC_WR_TX_SIZE` (44-byte control payload), `SMC_WR_TX_PEND_PRIV_SIZE` (32-byte opaque completion context), `struct smc_wr_tx_pend_priv`, `struct smc_wr_rx_handler`, and inlines for WR ID generation, link ref hold/put, CQ draining, and RX repost (`smc_wr_rx_post()`).
- Integration/risk/study notes: `smc_wr_rx_post()` increments `wr_rx_id` non-atomically and is documented by usage context rather than enforced locally. These helpers encode assumptions about tasklet/process ownership and link sendability that higher layers must preserve.

## `sources/bpf-next/net/socket.c`
- Purpose: core BSD-socket file/syscall layer. This file owns `sockfs`, the socket file operations, top-level syscall implementations, protocol-family registration, and shared helpers for send/recv/ioctl/setsockopt/getsockopt.
- Important symbols/dependencies: `socket_file_ops`, `sock_alloc()/sock_alloc_file()`, `sock_sendmsg()/sock_recvmsg()`, `__sys_socket*`, `__sys_sendmsg/__sys_recvmsg`, `do_sock_setsockopt()/do_sock_getsockopt()`, and `sock_register()/sock_unregister()`. It depends on protocol `proto_ops`, LSM hooks, cgroup/BPF sockopt hooks, compat shims, splice hooks, and sockfs inode/xattr plumbing.
- Integration/risk/study notes: this is the generic entry layer every address family plugs into, so refcounting and module-owner transitions are critical. Usercopy/compat paths are broad and subtle; notable fast paths include LSM bypass reuse for repeated `sendmmsg()` destinations and direct fallback to protocol-specific `splice_read`, `ioctl`, and sockopt handlers.

## `sources/bpf-next/net/strparser/Kconfig`
- Purpose: declares the `CONFIG_STREAM_PARSER` build option.
- Important symbols/configuration: `config STREAM_PARSER` is a `def_bool n`, so the parser is opt-in and disabled by default unless selected elsewhere.
- Integration/risk/study notes: because there is no prompt/help text here, enablement intent must come from other Kconfig entries that `select` or depend on it.

## `sources/bpf-next/net/strparser/Makefile`
- Purpose: build glue for the stream parser.
- Important symbols/configuration: compiles `strparser.o` when `CONFIG_STREAM_PARSER` is enabled.
- Integration/risk/study notes: no composite objects or optional pieces; the feature is all-or-nothing from this directory’s perspective.

## `sources/bpf-next/net/strparser/strparser.c`
- Purpose: generic streaming message parser over socket receive buffers or externally supplied skbs. It assembles complete messages across skb boundaries, applies callback-driven parsing, and delivers completed messages upward.
- Important symbols/dependencies: `strp_init()`, `strp_process()`, `strp_data_ready()`, `strp_done()`, `strp_unpause()`, `_strp_msg()` in `skb->cb`, and the internal work/timer machinery. It depends on caller-supplied callbacks (`parse_msg`, `rcv_msg`, optional locking and read_sock hooks), a dedicated workqueue `kstrp`, and socket error reporting when bound to a lower `sk`.
- Integration/risk/study notes: the hard parts are skb cloning/unsharing, `frag_list` growth, and partial-header vs partial-message accounting (`accum_len`, `full_len`, `need_bytes`). Timeout and parser-error paths abort the stream and may set `sk_err`, so upper layers must treat this as a transport-affecting component, not just a passive parser.

## `sources/bpf-next/net/sunrpc/Kconfig`
- Purpose: Kconfig surface for SUNRPC, GSS, debugging, tests, and RDMA transport.
- Important symbols/configuration: base symbols `SUNRPC`, `SUNRPC_GSS`, `SUNRPC_BACKCHANNEL`, `SUNRPC_SWAP`, Kerberos support `RPCSEC_GSS_KRB5` plus enctype suboptions, `RPCSEC_GSS_KRB5_KUNIT_TEST`, debug knobs `SUNRPC_DEBUG` / `SUNRPC_DEBUG_TRACE`, and RDMA transport `SUNRPC_XPRT_RDMA`. Several entries `select` crypto or support symbols automatically.
- Integration/risk/study notes: defaults are intentionally opinionated in a few places (`RPCSEC_GSS_KRB5` default y, AES/SHA1 enctype default y, RDMA defaulting with InfiniBand). Debugging depends on `SYSCTL` or `TRACING`, so instrumentation availability is build-dependent.

## `sources/bpf-next/net/sunrpc/Makefile`
- Purpose: build composition for the SUNRPC subsystem.
- Important symbols/configuration: `sunrpc.o` aggregates the core object list; `auth_gss/` and `xprtrdma/` are separate subdirectories enabled by `CONFIG_SUNRPC_GSS` and `CONFIG_SUNRPC_XPRT_RDMA`. Optional objects are added for debugfs, backchannel, proc stats, and sysctl.
- Integration/risk/study notes: this file shows that SUNRPC is split between a monolithic core object and feature subtrees, so Kconfig choices materially change both feature set and object layout.

## `sources/bpf-next/net/sunrpc/addr.c`
- Purpose: converts between socket addresses, presentation addresses, and RPC universal addresses for IPv4/IPv6.
- Important symbols/dependencies: `rpc_ntop()`, `rpc_pton()`, `rpc_sockaddr2uaddr()`, and `rpc_uaddr2sockaddr()`. IPv6 support is conditional; scope-ID parsing resolves link-local `%scope` values via device lookup or numeric interface index in the target net namespace.
- Integration/risk/study notes: universal addresses encode port as `.hibyte.lobyte`, matching rpcbind/NFS expectations. Most helpers return `0` on parse/truncation failure rather than errno, so callers must treat zero-length results as errors. Scope IDs are only accepted for link-local IPv6 addresses, which is an intentional validation boundary.

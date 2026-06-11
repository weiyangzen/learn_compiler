## `sources/bpf-next/net/rds/send.c`
- Purpose: core RDS transmit path. Handles user `sendmsg()`, message queuing, retransmit bookkeeping, ACK-driven cleanup, probe/ping/pong generation, and transport dispatch for data, RDMA, and atomic operations.
- Important symbols/configuration: `send_batch_count` module param throttles `rds_send_xmit()` loop; `rds_send_path_reset()` rewinds per-path transmit state and requeues retransmits; `rds_send_xmit()` is the single-message-at-a-time engine guarded by `RDS_IN_XMIT`; `rds_send_queue_rm()` places a message on both socket and connection queues and assigns `h_sequence`; `rds_sendmsg()` validates sockaddr/CMSGs and selects a connection path; probe helpers are `rds_send_probe()`, `rds_send_ping()`, `rds_send_pong()`.
- Dependencies: heavily coupled to `rds.h` state/flags, transport ops (`xmit`, `xmit_rdma`, `xmit_atomic`, `xmit_path_prepare/complete`), congestion helpers, message lifetime helpers, workqueues, and sysctls such as `rds_sysctl_max_unacked_*`.
- Integration role: this is the boundary between socket API and transport-specific senders. TCP and other transports inherit the same queueing/ACK/removal semantics by implementing the transport hooks.
- Risks: dense locking/refcount choreography across `cp_lock`, `rs_lock`, `m_rs_lock`, waitqueues, and bitflags; error paths around `RDMA_MAP` cleanup and notifier movement are subtle; multipath catch-up logic intentionally delays nonzero lanes; `same_rm` stuck detection suggests possible forward-progress bugs under partial transport sends.
- Study notes: track the three message sub-ops separately (`rdma`, `atomic`, `data`); observe that messages move `send_queue -> retrans` before actual transmit; ACK cleanup ultimately funnels through `rds_send_remove_from_sock()`.

## `sources/bpf-next/net/rds/stats.c`
- Purpose: defines global per-CPU RDS statistics storage and exposes a snapshot formatter for the RDS info interface.
- Important symbols/configuration: `DEFINE_PER_CPU_SHARED_ALIGNED(struct rds_statistics, rds_stats)` exports counters; `rds_stat_names[]` is the ABI-facing name order; `rds_stats_info()` aggregates all CPUs and appends transport-specific stats via `rds_trans_stats_info_copy()`.
- Dependencies: relies on `rds_info_*` iterator/registration helpers and on transport modules supplying `stats_info_copy`.
- Integration role: common stats root for the RDS subsystem; user-visible tooling gets both generic and transport counters from here.
- Risks: name order and struct layout must stay in sync with `struct rds_statistics`; short user buffers suppress copying of generic counters but still report sizing.
- Study notes: `rds_stats_info_copy()` is the reusable formatter also used by transport-specific stats code.

## `sources/bpf-next/net/rds/sysctl.c`
- Purpose: registers global `net/rds` sysctls controlling reconnect timing, ACK pacing, and ping enablement.
- Important symbols/configuration: exported globals `rds_sysctl_reconnect_min_jiffies`, `rds_sysctl_reconnect_max_jiffies`, `rds_sysctl_max_unacked_packets`, `rds_sysctl_max_unacked_bytes`, `rds_sysctl_ping_enable`; table entries use `proc_doulongvec_ms_jiffies_minmax` and `proc_dointvec`.
- Dependencies: tied directly to reconnect logic in `threads.c` and ACK-request logic in `send.c`.
- Integration role: runtime tuning surface for all RDS transports.
- Risks: min/max fields cross-reference each other; incorrect units would affect backoff behavior globally.
- Study notes: initialization converts only the minimum from ms to jiffies explicitly; max defaults to `HZ`.

## `sources/bpf-next/net/rds/tcp.c`
- Purpose: top-level RDS-over-TCP transport module. Owns transport registration, per-netns setup, socket callback interposition, sysctl wiring, connection object allocation, and teardown.
- Important symbols/configuration: `rds_tcp_transport` advertises TCP transport ops and marks `.t_mp_capable = 1`; `rds_tcp_set_callbacks()/restore/reset_callbacks()` replace TCP socket callbacks with RDS handlers; `rds_tcp_conn_alloc()` allocates one `rds_tcp_connection` per `RDS_MPATH_WORKERS`; per-net sysctls are `rds_tcp_sndbuf` and `rds_tcp_rcvbuf`.
- Dependencies: depends on `tcp.h` submodules (`tcp_connect.c`, `tcp_listen.c`, `tcp_recv.c`, `tcp_send.c`, `tcp_stats.c`), RDS connection core, pernet API, and generic socket/TCP internals.
- Integration role: transport glue between generic RDS connection/send/recv state machines and actual TCP sockets. Also provides info-export handlers for TCP-specific inspection.
- Risks: callback swapping and socket ownership transitions are concurrency-heavy; unload/netns teardown walks shared global connection lists; sysctl writes forcibly drop live paths to retune sockets.
- Study notes: watch the dual tracking lists: `rds_tcp_tc_list` for info export and `rds_tcp_conn_list` for lifetime cleanup. IPv4-only vs IPv6-inclusive counters are intentionally अलग.

## `sources/bpf-next/net/rds/tcp.h`
- Purpose: internal interface for the RDS TCP transport.
- Important symbols/configuration: `struct rds_tcp_net` stores per-net listen socket, accepted socket staging, work item, and sysctl data; `struct rds_tcp_connection` stores socket callback originals, in-progress incoming assembly, transport work items, and ACK-tracking fields; `struct rds_tcp_statistics` names TCP-specific per-CPU counters.
- Dependencies: included by all RDS TCP source files; assumes types from `rds.h`, TCP, and generic networking headers.
- Integration role: shared ABI between TCP transport compilation units; defines which helpers each submodule exports.
- Risks: fields like `t_sock`, `t_tinc`, and callback pointers are touched from several concurrent paths and require the locking contracts described in comments.
- Study notes: `t_last_sent_nxt`, `t_last_expected_una`, and `t_last_seen_una` are central to TCP ACK-to-RDS message completion mapping.

## `sources/bpf-next/net/rds/tcp_connect.c`
- Purpose: manages outbound TCP connection establishment, state-change callback handling, and path shutdown for RDS/TCP.
- Important symbols/configuration: `rds_tcp_state_change()` maps TCP state transitions into RDS path transitions/drops; `rds_tcp_conn_path_connect()` creates/binds a kernel TCP socket, encodes `cp_index` into the low bits of the ephemeral source port, installs callbacks, and starts nonblocking connect; `rds_tcp_conn_path_shutdown()` gracefully shuts down, drains receive data, drops acked sends, and restores callbacks.
- Dependencies: uses `rds_addr_cmp()`, `rds_connect_path_complete()`, `rds_send_path_drop_acked()`, `rds_tcp_is_acked()`, and TCP socket helpers.
- Integration role: connection-state bridge between RDS path lifecycle (`DOWN/CONNECTING/UP/...`) and TCP’s state machine.
- Risks: duelling SYN handling is subtle and intentionally transitions through `RDS_CONN_RESETTING`; shutdown waits up to 5 seconds for receive drain and may still drop messages if TCP does not advance.
- Study notes: the source-port modulo scheme is the visible multipath lane selector; callbacks are set before `kernel_connect()` because TCP may start calling them immediately.

## `sources/bpf-next/net/rds/tcp_listen.c`
- Purpose: incoming TCP accept path for RDS/TCP, including listener initialization, accepted-socket routing to connection paths, and listener callback handling.
- Important symbols/configuration: `rds_tcp_keepalive()` programs short keepalive timers; `rds_tcp_accept_one_path()` selects a free `cp` using source-port modulo when sport indexing is enabled; `rds_tcp_accept_one()` accepts/stashes/reset/drops sockets based on address ordering and slot availability; `rds_tcp_listen_init()/stop()` create and dismantle the kernel listen socket on port `RDS_TCP_PORT`.
- Dependencies: depends on `rds_conn_create()`, `rds_conn_path_transition/drop/connect_if_down`, `rds_send_ping()`, and the callback-install functions from `tcp.c`.
- Integration role: server-side complement to `tcp_connect.c`; feeds accepted TCP sockets into existing or newly created RDS connections.
- Risks: preserving `rds_tcp_accepted_sock` on `-ENOBUFS` is critical because data may already be ACKed at TCP level; path-0 special-casing and address ordering logic are essential to avoid connection duels and lane mismatch.
- Study notes: `rds_tcp_listen_data_ready()` is attached to the listening socket and queues accept work only for `TCP_LISTEN`; child sockets use the original readability callback.

## `sources/bpf-next/net/rds/tcp_recv.c`
- Purpose: receive-side framing for RDS over TCP. Reassembles an RDS header and payload from TCP stream skbs, delivers completed messages, and handles congestion-map packets specially.
- Important symbols/configuration: `struct rds_tcp_incoming` wraps `rds_incoming` plus an skb list; `rds_tcp_data_recv()` is the `tcp_read_sock()` callback that incrementally fills header/data; `rds_tcp_cong_recv()` copies a full congestion bitmap into the connection’s congestion map; `rds_tcp_data_ready()` tries atomic-context draining and schedules worker fallback on `-ENOMEM`.
- Dependencies: uses `tcp_read_sock`, skb clone/extract helpers, RDS incoming delivery (`rds_recv_incoming`), congestion APIs, and TCP callback interposition from `tcp.c`.
- Integration role: stream-to-message decoder for the TCP transport, invoked both from callback context and the receive worker.
- Risks: partial-header/partial-payload bookkeeping (`t_tinc_hdr_rem`, `t_tinc_data_rem`) must survive callback/workqueue interleaving; memory pressure can defer processing; bad length fields can corrupt expectations.
- Study notes: completed `tinc` ownership transfers through `rds_inc_put()` after handoff; receive queue emptying also wakes shutdown waiters.

## `sources/bpf-next/net/rds/tcp_send.c`
- Purpose: TCP transport implementation of the generic RDS transmit hook.
- Important symbols/configuration: `rds_tcp_xmit_path_prepare/complete()` toggle TCP corking around a send batch; `rds_tcp_xmit()` maps an RDS message to a TCP header write plus page-spliced payload writes; `rds_tcp_is_acked()` interprets `m_ack_seq` against TCP `snd_una`; `rds_tcp_write_space()` converts TCP buffer progress into RDS ACK cleanup and send-worker wakeups.
- Dependencies: called from generic `rds_send_xmit()`; depends on TCP send APIs, `rds_send_path_drop_acked()`, and per-connection ACK sequence tracking in `struct rds_tcp_connection`.
- Integration role: the concrete sender for RDS/TCP and the place where TCP byte-level ACKs become RDS message-level completion.
- Risks: correctness depends on setting `RDS_MSG_HAS_ACK_SEQ` only after `m_ack_seq` is fully initialized; short writes/EAGAIN are normal and must not look fatal; non-EAGAIN send failures trigger path drop/reconnect.
- Study notes: payload uses `MSG_SPLICE_PAGES`, so page-backed SG entries matter; write-space callback reasserts `SOCK_NOSPACE` deliberately to keep future ACK notifications flowing.

## `sources/bpf-next/net/rds/tcp_stats.c`
- Purpose: defines TCP transport per-CPU stats storage and export logic.
- Important symbols/configuration: `DEFINE_PER_CPU(struct rds_tcp_statistics, rds_tcp_stats)`; exported stat name order in `rds_tcp_stat_names[]`; `rds_tcp_stats_info_copy()` aggregates and formats counters if caller-provided space is sufficient.
- Dependencies: reuses generic `rds_stats_info_copy()` from `stats.c`.
- Integration role: plugged into `rds_tcp_transport.stats_info_copy` and then surfaced by the generic stats walker.
- Risks: exported count is always the full name array length even if copying is skipped due to insufficient `avail`.
- Study notes: only five counters are visible here, so transport-specific observability is intentionally narrow.

## `sources/bpf-next/net/rds/threads.c`
- Purpose: shared RDS worker-thread infrastructure plus reconnect backoff and IPv6 address comparison helper.
- Important symbols/configuration: `rds_wq` is a singlethread workqueue (`krdsd`); `rds_connect_path_complete()` transitions to `UP` and queues immediate send/recv work; `rds_queue_reconnect()` performs random exponential backoff bounded by RDS sysctls; `rds_connect_worker()`, `rds_send_worker()`, `rds_recv_worker()`, `rds_shutdown_worker()` are the main deferred state-machine runners; `rds_addr_cmp()` orders IPv6 addresses.
- Dependencies: transport `conn_path_connect` and `recv_path` callbacks, global sysctl variables, path-state transitions, workqueue APIs.
- Integration role: serializes RDS connection management outside interrupt/callback context. TCP-specific logic plugs into this via transport hooks and address-ordering checks.
- Risks: single-thread workqueue simplifies ordering but can serialize unrelated connections; reconnect suppression for TCP when local address is greater is a hard policy dependency for duel avoidance.
- Study notes: send/recv workers interpret only `-EAGAIN` and `-ENOMEM` as retry-worthy.

## `sources/bpf-next/net/rds/transport.c`
- Purpose: transport registry and selection layer for RDS.
- Important symbols/configuration: `rds_trans_modules[]` maps transport type to autoloadable module name; `transports[]` plus `rds_trans_sem` hold registered transports; `rds_trans_get_preferred()` selects the first transport whose `laddr_check()` succeeds, with loopback fast-path to `rds_loop_transport`; `rds_trans_stats_info_copy()` fans out stats collection.
- Dependencies: module loader, transport descriptors from individual modules, loopback transport.
- Integration role: central plug-in point allowing generic RDS code to locate and reference a transport implementation by type or by destination/local-address suitability.
- Risks: preferred transport choice is first-match in registration order; unloading correctness depends on module refcounting via `try_module_get/module_put`.
- Study notes: TCP is module name `rds_tcp`; IB is `rds_rdma`; stats iteration unmaps the iterator first via `rds_info_iter_unmap()`.

## `sources/bpf-next/net/rfkill/Kconfig`
- Purpose: Kconfig surface for the RFKill subsystem and optional input/GPIO/LED integration.
- Important symbols/configuration: `RFKILL` main tristate; `RFKILL_LEDS` auto-enabled when LED triggers are available; `RFKILL_INPUT` default-on except expert builds; `RFKILL_GPIO` optional generic GPIO-backed driver.
- Dependencies: `LEDS_TRIGGERS`, `INPUT`, `GPIOLIB`, and `COMPILE_TEST`.
- Integration role: controls which source files in `net/rfkill` build and which runtime features in `core.c` are compiled in.
- Risks: LED/input booleans are tightly coupled to compile-time `#ifdef`s in `core.c` and `input.c`.
- Study notes: `RFKILL_INPUT` is a bool, not tristate, so input support is baked into `rfkill` when enabled.

## `sources/bpf-next/net/rfkill/Makefile`
- Purpose: build composition for RFKill.
- Important symbols/configuration: `rfkill-y += core.o`; conditional `input.o` on `CONFIG_RFKILL_INPUT`; `obj-$(CONFIG_RFKILL) += rfkill.o`; separate `rfkill-gpio.o` module/object on `CONFIG_RFKILL_GPIO`.
- Dependencies: mirrors Kconfig feature toggles exactly.
- Integration role: creates the aggregated `rfkill` object and optional GPIO driver.
- Risks: none beyond standard Kbuild coupling.
- Study notes: `rfkill-gpio` can be built independently of `rfkill` being built-in vs module, as long as config permits.

## `sources/bpf-next/net/rfkill/core.c`
- Purpose: main RFKill subsystem implementation: device registration, global state management, sysfs and miscdevice user APIs, event delivery, polling, PM hooks, and optional LED/input integration.
- Important symbols/configuration: `struct rfkill` stores per-device state bits (`RFKILL_BLOCK_HW`, `RFKILL_BLOCK_SW`, etc.), ops, work items, and sysfs device; `rfkill_global_states[]` tracks per-type global software block state; `/dev/rfkill` uses `struct rfkill_data` queues of `rfkill_event_ext`; registration path is `rfkill_alloc() -> rfkill_register()` and teardown is `rfkill_unregister()/rfkill_destroy()`.
- Dependencies: optional `CONFIG_RFKILL_LEDS` and `CONFIG_RFKILL_INPUT`; device model, miscdevice, workqueues, capability checks, and driver-provided `rfkill_ops`.
- Integration role: central control plane for all RF-killable radios. Drivers register an `rfkill` object; userspace sees sysfs plus `/dev/rfkill`; input layer can toggle global state.
- Risks: global mutex is intentionally coarse and comments note potential AB-BA deadlocks with driver locks; state transitions are split between global mutex and per-device spinlock; event fanout caps per-fd queue at `MAX_RFKILL_EVENT`; `rfkill_set_block()` may query hardware before setting software state.
- Study notes: `persistent` controls whether registration syncs from global state or preserves preinitialized software state; sysfs `soft` and `state` writes both route through `rfkill_set_block()`.

## `sources/bpf-next/net/rfkill/input.c`
- Purpose: input-layer bridge that translates key/switch events into rfkill global or per-type operations with rate limiting.
- Important symbols/configuration: module param `master_switch_mode` selects `unlock`, `restore`, or `unblock all` semantics for `SW_RFKILL_ALL`; delayed work `rfkill_op_work` serializes operations; per-type pending/state bitmaps coalesce repeated toggle requests.
- Dependencies: input subsystem, `rfkill.h` core helpers, delayed work, and global EPO state.
- Integration role: optional policy layer for keyboard/hardware switch events; feeds only the public rfkill core APIs.
- Risks: toggles are coalesced and rate-limited, so rapid keypresses may intentionally compress state changes; EPO state blocks normal toggles.
- Study notes: `rfkill_start()` samples initial `SW_RFKILL_ALL` switch state when an input device is attached.

## `sources/bpf-next/net/rfkill/rfkill-gpio.c`
- Purpose: generic GPIO-backed RFKill platform driver with optional clock gating.
- Important symbols/configuration: `struct rfkill_gpio_data` tracks reset/shutdown GPIOs, RFKill device, and optional clock; `rfkill_gpio_set_power()` is the driver’s `set_block` op; ACPI GPIO mapping defaults are provided for GPS-like devices; `default-blocked` property initializes software-blocked state.
- Dependencies: RFKill core API, GPIO consumer API, ACPI/OF platform data, optional clocks, DMI quirk table.
- Integration role: concrete RFKill device provider for simple platforms where radio power is controlled by GPIO lines.
- Risks: assumes at least one GPIO exists; clock enable/disable ordering is tied to block state; DMI denylist prevents loading on known-bad firmware descriptions.
- Study notes: type can come from firmware properties or ACPI match-table `driver_data`; `gpiod_direction_output(..., true)` sets an initial blocked/off posture before registration.

## `sources/bpf-next/net/rfkill/rfkill.h`
- Purpose: tiny internal header exposing rfkill core helpers to `input.c`.
- Important symbols/configuration: declarations for `rfkill_switch_all()`, EPO helpers, global state query, and input handler init/exit.
- Dependencies: shared only within `net/rfkill`.
- Integration role: keeps `input.c` decoupled from `core.c` internals while using its exported control functions.
- Risks: minimal; header guard name (`__RFKILL_INPUT_H`) reflects its narrow internal scope.
- Study notes: there is no driver-facing API here; driver APIs come from the public kernel RFKill headers, not this file.

## `sources/bpf-next/net/rxrpc/Kconfig`
- Purpose: Kconfig for AF_RXRPC and related security/test/debug options.
- Important symbols/configuration: `AF_RXRPC` main tristate; optional `AF_RXRPC_IPV6`, `AF_RXRPC_INJECT_LOSS`, `AF_RXRPC_INJECT_RX_DELAY`, `AF_RXRPC_DEBUG`; security classes `RXKAD` and `RXGK`; test service `RXPERF`.
- Dependencies: selects crypto/keyring/net-udp-tunnel infrastructure; some debug knobs depend on `SYSCTL`.
- Integration role: drives the build matrix in the RxRPC Makefile and many `#ifdef`s throughout the subsystem.
- Risks: security backends are independently selectable and likely affect runtime feature availability.
- Study notes: help text explicitly says this is transport/session support, not application marshalling.

## `sources/bpf-next/net/rxrpc/Makefile`
- Purpose: build manifest for the RxRPC subsystem.
- Important symbols/configuration: `obj-$(CONFIG_AF_RXRPC) += rxrpc.o`; `rxrpc-y` lists the core object files; conditional additions for `PROC_FS`, `RXKAD`, `SYSCTL`, `RXGK`; optional `rxperf.o` when `CONFIG_RXPERF`.
- Dependencies: mirrors the Kconfig feature matrix.
- Integration role: defines the module/built-in composition for AF_RXRPC and its test service.
- Risks: none beyond ensuring config-gated objects match feature references.
- Study notes: `af_rxrpc.o` is just one unit in a larger composite object; many core behaviors live in other files not shown here.

## `sources/bpf-next/net/rxrpc/af_rxrpc.c`
- Purpose: AF_RXRPC socket family entrypoint. Implements socket creation, bind/connect/listen/send/shutdown/poll/release, kernel helper APIs, and subsystem init/exit.
- Important symbols/configuration: `rxrpc_proto`, `rxrpc_rpc_ops`, `rxrpc_family_ops`; module param `debug`; exported helpers include `rxrpc_kernel_lookup_peer()`, `rxrpc_kernel_begin_call()`, `rxrpc_kernel_shutdown_call()`, `rxrpc_kernel_check_life()`, and `rxrpc_kernel_set_notifications()`. `rxrpc_validate_address()` enforces `sockaddr_rxrpc` shape and underlying UDP transport family.
- Dependencies: large dependency surface on internal `ar-internal.h` helpers for peers, locals, calls, security, sysctls, queue management, and netns handling; also integrates with keyrings and generic socket/proto registration.
- Integration role: user/kernel API front door for RxRPC. It binds sockets to local endpoints, starts client calls, exposes server listen/backlog control, and wires the protocol into the kernel socket layer.
- Risks: socket state machine is strict (`RXRPC_UNBOUND`, `CLIENT_BOUND`, `SERVER_LISTENING`, etc.); several paths unlock the socket inside helper calls, so call-site assumptions must be precise; release path flushes workqueues and tears down calls/locals in a specific order.
- Study notes: `connect()` only stores a default destination, not a transport connection; `sendmsg()` auto-binds a local endpoint on first use; `listen()` only applies to service sockets with a nonzero service ID.

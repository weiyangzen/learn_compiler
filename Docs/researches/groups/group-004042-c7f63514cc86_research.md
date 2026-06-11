## `sources/bpf-next/net/can/af_can.c`
- Purpose: PF_CAN core module. It owns protocol registration (`proto_tab`), socket creation (`can_create()`), generic TX (`can_send()`), generic RX fanout/filtering, per-net namespace state, and packet handler registration for Classical CAN, CAN FD, and CAN XL.
- Important symbols/config: `stats_timer` module param enables proc/stat timer work; `rcv_cache` stores `struct receiver`; `proto_tab[CAN_NPROTO]` is RCU-protected protocol dispatch; `can_packet`/`canfd_packet`/`canxl_packet` register `ETH_P_CAN*` ingress handlers; `can_pernet_ops` allocates per-net `rx_alldev_list`, `pkg_stats`, `rcv_lists_stats`.
- RX filtering design: `can_rcv_list_find()` classifies subscriptions into specialized lists (`RX_ERR`, `RX_ALL`, `RX_FIL`, `RX_INV`, `rx_sff[]`, `rx_eff[]`) to reduce hot-path work. `effhash()` compresses 29-bit EFF IDs into a 10-bit bucket index. `can_rx_register()`/`can_rx_unregister()` maintain lists under `net->can.rcvlists_lock` with RCU deletion.
- TX/RX integration: `can_send()` validates frame type/MTU/device state, sets protocol, optionally clones for software loopback when driver lacks `IFF_ECHO`, then calls `dev_queue_xmit()`. RX entrypoints `can_rcv*()` validate skb shape via `can_skb_ext_find()` and `can_is_can*_skb()`, then `can_receive()` fans out to global and per-device subscriber lists.
- Concurrency/lifetime: protocol lookup uses RCU plus module refs (`try_module_get()`/`module_put()`); receiver removal is deferred with `call_rcu()`; module exit waits with `rcu_barrier()`. Per-net teardown removes procfs/timer state before freeing allocations.
- Risks/study notes: hot path assumes correct `can_ml_priv` and skb extensions; malformed skbs are dropped with one-time warnings. `can_rx_unregister()` warns instead of failing hard if entry is missing, reflecting races during socket/device teardown. `BUILD_BUG_ON` in `can_init()` enforces ABI assumptions across `can_frame`, `canfd_frame`, and `canxl_frame`.

## `sources/bpf-next/net/can/af_can.h`
- Purpose: internal PF_CAN core header for receiver bookkeeping and statistics, plus procfs hooks.
- Important symbols: `struct receiver` is the subscription node used by `af_can.c`; fields include match key (`can_id`, `mask`), callback, caller identity string, optional owning socket, and RCU hook.
- Statistics structures: `struct can_pkg_stats` tracks totals, deltas, and rate snapshots; `struct can_rcv_lists_stats` tracks receive-list population and resets.
- Dependencies: relies on Linux CAN types (`canid_t`, `struct sk_buff`, `struct sock`) and timer/proc support supplied elsewhere.
- Integration role: shared contract between `af_can.c` and proc/stat code (`can_init_proc`, `can_remove_proc`, `can_stat_update`).
- Study notes/risk: layout is intentionally minimal; receiver lifetime depends on RCU and optional socket refs held in core code, not in this header.

## `sources/bpf-next/net/can/bcm.c`
- Purpose: CAN Broadcast Manager protocol (`CAN_BCM`, alias `can-proto-2`). It provides userspace-controlled TX scheduling, RX content filtering/change detection, throttling, timeouts, and procfs introspection.
- Important symbols/config: `struct bcm_op` is the central operation object for RX/TX jobs; `struct bcm_sock` stores bound interface, operation lists, drop stats, notifier membership, and optional proc entry. Macros like `MAX_NFRAMES`, `REGMASK()`, `CFSIZ()` and private RX flag bits define protocol limits and frame handling.
- TX path: `bcm_tx_setup()` creates or updates cyclic send jobs, stores CAN/CAN FD frames, configures timers (`ival1`, `ival2`, `count`), and uses `bcm_can_tx()` plus `bcm_tx_timeout_handler()` to transmit and optionally emit `TX_EXPIRED`. `bcm_tx_send()` handles one-shot sends.
- RX path: `bcm_rx_setup()` registers `bcm_rx_handler()` through `can_rx_register()`. RX logic supports simple filters, multiplexed comparisons, RTR auto-replies, timeout watchdogs, and throttled `RX_CHANGED` delivery using `last_frames`, `bcm_rx_cmp_to_index()`, and `bcm_rx_thr_handler()`.
- Userspace interface: `bcm_sendmsg()` interprets BCM opcodes (`TX_SETUP`, `RX_SETUP`, `*_DELETE`, `*_READ`, `TX_SEND`); `bcm_recvmsg()` returns queued `bcm_msg_head + frames`, address info via `skb->cb`, and internal traffic flags via out-of-band `MSG_DONTROUTE`/`MSG_CONFIRM`.
- Integration/deps: depends heavily on PF_CAN core (`can_send`, `can_rx_register`, `can_rx_unregister`), hrtimers, procfs, and netdevice notifiers. `bcm_notifier()` cleans up registrations and reports `ENODEV`/`ENETDOWN` to affected sockets.
- Risks/study notes: code mixes list traversal, timers, notifier-driven teardown, and RCU-delayed frees. Updates that increase `nframes` are intentionally rejected (`-E2BIG`) to avoid realloc/locking complexity. `get_u64()` assumes 8-byte aligned access based on caller guarantees.

## `sources/bpf-next/net/can/gw.c`
- Purpose: netlink-configured CAN gateway/router/bridge (`can-gw`). It registers routing jobs that match incoming CAN/CAN FD frames, optionally modify them, recompute checksums, and retransmit to another CAN device.
- Important symbols/config: `max_hops` module param bounds routing loops; `struct cf_mod` precomputes modification functions and checksum recipes; `struct cgw_job` stores counters, source/destination devices, filter, per-job hop limit, flags, and RCU-managed `cf_mod`.
- Hot path: `can_can_gw_rcv()` is the receive callback registered via `can_rx_register()`. It enforces CAN/CAN FD mode, reads `can_skb_ext`, drops over-hop or down-device traffic, clones/copies the skb, increments `can_gw_hops`, applies queued mod functions, optionally updates CRC8/XOR checksum bytes, then transmits via `can_send()`.
- Netlink control plane: `cgw_parse_attr()` parses `RTM_NEWROUTE/DELROUTE/GETROUTE` attributes using `cgw_policy`, building `cf_mod` and `can_can_gw` parameters. `cgw_create_job()` installs or updates jobs; `cgw_remove_job()` removes one or all; `cgw_dump_jobs()` serializes active jobs through `cgw_put_job()`.
- Frame modification model: separate AND/OR/XOR/SET operators exist for Classic CAN and CAN FD. For Classic CAN, DLC handling uses `mod_*_ccdlc()` to preserve `len8_dlc` semantics. Checksum handlers are specialized into relative/forward/reverse variants at parse time to minimize per-frame branching.
- Integration/deps: uses PF_CAN filter registration, skb CAN extensions, rtnetlink handlers, per-net `net->can.cgw_list`, and device notifier cleanup on `NETDEV_UNREGISTER`.
- Risks/study notes: direct `u64` data casts and in-place frame edits depend on CAN frame layout/alignment. UID-based updates replace `cf_mod` under RCU only if interfaces/filter match. Misconfiguration protection is largely runtime-drop based (`deleted_frames`, `dropped_frames`) rather than proactive rejection.

## `sources/bpf-next/net/can/isotp.c`
- Purpose: ISO 15765-2 transport protocol socket implementation (`CAN_ISOTP`, alias `can-proto-6`) over CAN/CAN FD, including segmentation, reassembly, flow control, padding checks, half duplex, and broadcast modes.
- Important symbols/config: `max_pdu_size` module param caps dynamically enlarged PDU buffers; transport states are `ISOTP_IDLE`, `ISOTP_WAIT_FIRST_FC`, `ISOTP_WAIT_FC`, `ISOTP_WAIT_DATA`, `ISOTP_SENDING`, `ISOTP_SHUTDOWN`. `struct tpcon` holds per-direction buffer/state; `struct isotp_sock` owns timers, protocol options, low-level CAN parameters, and RX/TX state machines.
- RX state machine: `isotp_rcv()` decodes PCI type and dispatches to `isotp_rcv_sf()`, `isotp_rcv_ff()`, `isotp_rcv_cf()`, or `isotp_rcv_fc()`. It enforces MTU match, optional extended addressing, optional padding validation, SN checking, RX timeout handling, and dynamic buffer growth up to `max_pdu_size`.
- TX state machine: `isotp_sendmsg()` serializes a whole PDU into SF or FF+CF sequence, waits for idle state, prepares first skb, sets echo/FC timers, and optionally blocks until transmission completes (`CAN_ISOTP_WAIT_TX_DONE`). `isotp_send_cframe()`, `isotp_create_fframe()`, `isotp_rcv_echo()`, and timers coordinate paced CF transmission and echo-based progress.
- Options/configuration: `setsockopt` supports `CAN_ISOTP_OPTS`, flow control parameters, forced STmin values, and low-level link-layer options (`struct can_isotp_ll_options`). Broadcast flags are normalized so SF broadcast wins over CF broadcast if both are requested.
- Integration/deps: uses PF_CAN core RX registration for `rxid` and `txid` echo, hrtimers for FC/echo/inter-frame timing, netdevice notifier cleanup, and `can_send()` loopback behavior for protocol progress.
- Risks/study notes: concurrency is mostly socket lock plus a dedicated `rx_lock` around frame reception to defend against state inconsistency. Static inline helpers `padlen`, `check_pad`, and `check_optimized` embody protocol compliance rules and are worth tracing first. Buffer growth swaps `buf` pointers without freeing old dynamic buffers until destruction.

## `sources/bpf-next/net/can/j1939/Kconfig`
- Purpose: Kconfig entry for SAE J1939 support.
- Important config: `CONFIG_CAN_J1939` is a tristate depending on `CAN`.
- Integration role: enables building the in-kernel J1939 socket type and related transport/network-management logic.
- Study notes: help text explicitly scopes implementation to J1939-21 and J1939-81.

## `sources/bpf-next/net/can/j1939/Makefile`
- Purpose: build recipe for the J1939 module.
- Important config: `obj-$(CONFIG_CAN_J1939) += can-j1939.o`.
- Composition: the aggregated object is built from `address-claim.o`, `bus.o`, `main.o`, `socket.o`, and `transport.o`.
- Integration role: confirms the visible files are only part of the module; `transport.o` is a key unseen dependency.

## `sources/bpf-next/net/can/j1939/address-claim.c`
- Purpose: J1939 address-claim handling. It validates outgoing claim traffic, tracks observed NAME<->SA ownership from bus traffic, and annotates received packets with resolved source/destination names.
- Important symbols: `j1939_skb_to_name()` decodes 64-bit NAME from payload; `j1939_ac_msg_is_request()` recognizes requests for PGN `J1939_PGN_ADDRESS_CLAIMED`; `j1939_ac_fixup()` resolves source/destination names to addresses before send; `j1939_ac_process()` updates ECU mapping state on receive.
- Integration role: called from `main.c` receive path before transport/simple/socket delivery, and from `j1939_send_one()` before CAN ID formation. It bridges packet metadata in `j1939_sk_buff_cb` with the ECU cache in `j1939_priv`.
- Address-claim semantics: outgoing claims must be 8 bytes, NAME-consistent, unicast SA, and broadcast destination. Incoming claims trigger 250 ms delayed address commitment via ECU timers; contention is resolved by comparing NAME values and unmapping losers.
- Dependencies: uses ECU helpers from `bus.c` (`j1939_ecu_get_by_*`, `j1939_ecu_unmap*`, timer helpers) and protocol constants from `j1939-priv.h`.
- Risks/study notes: most correctness depends on lock-protected ECU lifetime rules described in comments. Logic intentionally treats bus echo as authoritative ordering, so sent claims are processed only when they come back through RX.

## `sources/bpf-next/net/can/j1939/bus.c`
- Purpose: internal ECU/address cache manager for J1939. It maintains NAME-based ECU objects, address mappings, reference counts, delayed address-claim commit timers, and local-ECU usage counts.
- Important symbols: `struct j1939_ecu` lifetime is `kref`-managed; `j1939_ecu_map_locked()` and `j1939_ecu_unmap_locked()` maintain `priv->ents[addr]`; `j1939_ecu_timer_start()` schedules 250 ms claim confirmation; `j1939_name_to_addr()` resolves usable source/destination addresses; `j1939_local_ecu_get/put()` track locally used SAs/NAMEs.
- Integration role: backing store for address-claim logic and for transport/socket decisions about whether an SA is local. `priv->ents[].nusers` is read elsewhere to set local-source/local-destination flags.
- Concurrency/lifetime: `priv->lock` guards ECU list and address table; mapping holds an extra ECU ref while active; claim timer takes and drops another ref. `__j1939_ecu_release()` removes the ECU from the list and drops the parent `j1939_priv` reference.
- Risks/study notes: mapping and `nusers` counters are subtly coupled. `j1939_local_ecu_get/put()` increment both address-table and ECU-local user counts, so transport behavior depends on balanced calls from socket bind/release. Unmap helpers no-op for non-unicast or already-unmapped ECUs.

## `sources/bpf-next/net/can/j1939/j1939-priv.h`
- Purpose: private J1939 core header defining shared data structures, constants, helper prototypes, and socket/session contracts for the module.
- Important symbols: `struct j1939_priv` holds ECU cache, active transport sessions, socket list, per-device refs, and packet-size limits. `struct j1939_sk_buff_cb` is the skb control block carrying J1939 addressing, offset, flags, priority, and timestamp key. `struct j1939_session` models TP/ETP/simple transport state. `struct j1939_sock` holds bind/connect state, filters, pending-count, and per-socket session queue.
- Configuration/constants: abort/echo timeout macros, session states, packet-size limits (`J1939_MAX_TP_PACKET_SIZE`, `J1939_MAX_ETP_PACKET_SIZE`), transfer types (`J1939_TP`, `J1939_ETP`, `J1939_SIMPLE`), and socket state flags.
- Dependencies: pulls public `linux/can/j1939.h` ABI plus kernel socket infrastructure. It declares interfaces implemented across visible files and the unseen `transport.c`.
- Integration role: this is the module’s internal ABI. `main.c`, `address-claim.c`, `bus.c`, and `socket.c` all rely on the exact layout of `j1939_priv`, `j1939_session`, and `j1939_sk_buff_cb`.
- Risks/study notes: `BUILD_BUG_ON(sizeof(struct j1939_sk_buff_cb) > sizeof(skb->cb))` in the inline accessor makes `skb->cb` size a hard constraint. Many helper contracts assume caller-held locks (`*_locked` naming is meaningful).

## `sources/bpf-next/net/can/j1939/main.c`
- Purpose: core J1939/CAN bridge. It registers a broad CAN RX filter on each participating CAN netdevice, converts CAN frames into J1939 metadata, dispatches into address-claim/transport/simple/socket layers, and converts outgoing J1939 skbs back into CAN frames.
- Important symbols: `j1939_can_recv()` is the low-level ingress callback; `j1939_send_one()` performs final CAN ID/header construction and calls `can_send()`. `j1939_priv_create()`, `j1939_netdev_start()`, and `j1939_netdev_stop()` manage per-netdevice `j1939_priv` lifetime through `can_ml_priv->j1939_priv`.
- RX integration: `j1939_can_recv()` clones the skb, strips the CAN header, trims payload to DLC, populates `j1939_sk_buff_cb` (priority, SA, PGN, DA, locality flags), then calls `j1939_ac_recv()`, `j1939_tp_recv()`, `j1939_simple_recv()`, and `j1939_sk_recv()`.
- Netdevice lifecycle: a mutex (`j1939_netdev_lock`) serializes creation/lookup/removal of per-device private state. RX registration holds an extra `priv` ref, and final teardown is deferred through `rx_kref` plus `__j1939_rx_release()`.
- Outgoing path: `j1939_send_one()` sanitizes PGN/priority, invokes `j1939_ac_fixup()` for NAME/address resolution, rebuilds a `struct can_frame`, encodes 29-bit J1939 CAN ID fields, pads to 8 bytes, and transmits with loopback.
- Risks/study notes: receive-side clone-and-trim is central because upper J1939 layers operate on payload-only skbs. The ownership/refcount story around `j1939_priv`, RX unregister, and socket destruction is subtle and explicitly documented.

## `sources/bpf-next/net/can/j1939/socket.c`
- Purpose: user-facing J1939 socket implementation (`CAN_J1939`) covering bind/connect, send/recv, per-socket filtering, errqueue notifications, and per-socket transport-session queuing.
- Important symbols: `j1939_sk_recv_match_one()` applies bind/connect/filter logic; `j1939_sk_alloc_skb()` builds outgoing payload skbs plus `j1939_sk_buff_cb`; `j1939_sk_send_loop()` segments large writes into TP-sized chunks and queues/activates `j1939_session`s; `j1939_sk_errqueue()` emits timestamping/abort metadata.
- Bind/connect model: `j1939_sk_bind()` attaches the socket to a CAN ifindex via `j1939_netdev_start()`, registers local NAME/SA usage, and inserts the socket into `priv->j1939_socks`. `j1939_sk_connect()` sets destination NAME/DA/PGN and requires prior bind. `j1939_sk_release()` waits for pending skbs or aborts active sessions.
- Receive path: `j1939_sk_recv()` clones matching skbs to all subscribed sockets except the origin. Matching combines socket state, broadcast permission, source/destination NAME/SA logic, PGN filter, and optional `SO_J1939_FILTER` entries.
- Socket options: supports `SO_J1939_FILTER`, `SO_J1939_PROMISC`, `SO_J1939_ERRQUEUE`, and `SO_J1939_SEND_PRIO`. Errqueue support integrates with timestamping flags and carries protocol-specific stats via netlink attributes in `opt_stats`.
- Concurrency/lifetime: separate locks guard socket list membership, filter arrays, and per-socket session queue. `j1939_sk_sock_destruct()` is RCU-deferred and performs the final `j1939_priv_put()` to avoid racing RX callbacks that still dereference `priv`.
- Risks/study notes: teardown on device unregister is complex (`j1939_sk_netdev_event_unregister()` rescans and forcibly unbinds sockets). The session queue ordering/activation logic is important for transport correctness and backpressure; it depends on balanced `j1939_sock_pending_add/del()` and session refs.

## `sources/bpf-next/net/sctp/stream.c`
Purpose: core SCTP stream lifecycle and stream-reconfiguration logic. It allocates input/output stream state, migrates queued data when stream counts change, and implements RFC-style stream reset/add-stream request/response handling.

Important symbols/configuration: `sctp_stream_init()`, `sctp_stream_update()`, `sctp_stream_free()`, `sctp_stream_clear()`, `sctp_send_reset_streams()`, `sctp_send_reset_assoc()`, `sctp_send_add_streams()`, and the `sctp_process_strreset_*()` handlers. `asoc->strreset_chunk`, `strreset_outstanding`, `strreset_inseq/outseq`, and `strreset_result[]` are the key reconf state machine fields.

Dependencies: scheduler callbacks from `stream_sched*` via `sctp_sched_ops_from_stream()`, chunk builders/senders like `sctp_make_strreset_*()` and `sctp_primitive_RECONF()`, TSN helpers from `tsnmap`, timer ownership on `transport->reconf_timer`, and ULP notifications via `sctp_ulpevent_make_*reset/change_event()`.

Integration role: sits between user-visible SCTP socket operations and transport/outqueue state. It coordinates stream topology changes with scheduler queues, on-wire RE-CONFIG chunks, and notification delivery.

Risks: many paths mutate association state before transmission succeeds, then roll back conditionally; correctness depends on `strreset_outstanding` and timer/chunk refcount symmetry. Queue-emptiness checks gate resets and association TSN reset; races or missed unscheduling could corrupt stream state. `sctp_stream_outq_migrate()` explicitly moves per-stream `ext` scheduler storage, so scheduler implementations must tolerate ownership transfer.

Study notes: follow the two-phase pattern: validate peer capability and local policy, build/send reconf chunk, then later reconcile state in `sctp_process_strreset_resp()`. The duplicate/old-request handling is sequence-based and caches the previous two results, which matters for retransmitted peer requests.

## `sources/bpf-next/net/sctp/stream_interleave.c`
Purpose: SCTP message interleaving implementation for I-DATA/I-FORWARD-TSN (RFC 8260 style). It replaces SSN-based ordering with MID/FSN-based reassembly, ordered delivery, unordered delivery, and partial-delivery handling.

Important symbols/configuration: `sctp_make_idatafrag_empty()`, `sctp_chunk_assign_mid()`, `sctp_validate_idata()`, `sctp_ulpevent_idata()`, the `sctp_intl_*` reassembly/ordering helpers, and the two `struct sctp_stream_interleave` vtables `sctp_stream_interleave_0` and `_1`. `sctp_stream_interleave_init()` selects mode from `asoc->peer.intl_capable`.

Dependencies: uses `ulpqueue` queues (`reasm`, `reasm_uo`, `lobby`), stream MID accessors like `sctp_mid_peek/next/skip`, standard `sctp_make_reassembled_event()`, `sctp_enqueue_event()`, peer TSN map, and partial-delivery configuration from `sctp_sk(...)->pd_point`.

Integration role: provides the per-association stream-interleave operations table consumed by the wider SCTP stack for chunk construction, validation, data delivery, FORWARD-TSN handling, and reneging.

Risks: ordered and unordered paths are duplicated with separate state (`mid/fsn/pd_mode` vs `mid_uo/fsn_uo/pd_mode_uo`), so bugs can diverge. Reassembly ordering depends on sorted insertion by `(stream, mid, fsn)` and careful handling of `FIRST/MIDDLE/LAST` fragments. `sctp_generate_iftsn()` uses a fixed 10-entry skip array, so larger abandon sets are chunked implicitly by early break.

Study notes: compare `_0` vs `_1` vtables first; then read the receive path `sctp_ulpevent_idata()` and the I-FWD-TSN path `sctp_handle_iftsn()`. The main conceptual shift from classic SCTP is that delivery order is per-stream MID, not per-stream SSN/TSN.

## `sources/bpf-next/net/sctp/stream_sched.c`
Purpose: scheduler framework glue for SCTP outbound stream scheduling. It registers scheduler implementations, switches association scheduler policy, and exposes common helpers.

Important symbols/configuration: `sctp_sched_ops_register()`, `sctp_sched_ops_init()`, `sctp_sched_set_sched()`, `sctp_sched_get_sched()`, `sctp_sched_set_value()`, `sctp_sched_get_value()`, `sctp_sched_dequeue_done()`, `sctp_sched_dequeue_common()`, `sctp_sched_init_sid()`, `sctp_sched_ops_from_stream()`.

Dependencies: per-policy ops from `stream_sched_prio.c`, `stream_sched_rr.c`, `stream_sched_fc.c`, plus an in-file FCFS baseline. Uses `sctp_stream_init_ext()` for lazy per-stream scheduler-extension allocation.

Integration role: central indirection layer between `stream.c`/outqueue code and concrete scheduling policies. Scheduler changes reinitialize per-stream extensions and reschedule already-queued chunks.

Risks: changing scheduler mid-flight is subtle; `sctp_sched_set_sched()` must rebuild scheduling metadata without losing queued message grouping. The fallback to FCFS on initialization failure avoids a dead scheduler but may leave partial state if policy init code is buggy. Several FCFS `set/get/init/enqueue` functions are intentionally trivial/no-op, so behavior depends mainly on common lists.

Study notes: understand `out_curr`: it preserves the current fragmented message across scheduler switches or preemption when interleaving is unavailable. `sctp_sched_dequeue_common()` only unlinks queues and decrements `out_qlen`; all policy-specific fairness state is handled in `dequeue_done()`.

## `sources/bpf-next/net/sctp/stream_sched_fc.c`
Purpose: fair-capacity (`SCTP_SS_FC`) and weighted-fair-queueing (`SCTP_SS_WFQ`) outbound schedulers.

Important symbols/configuration: `sctp_sched_fc_sched()`, `sctp_sched_fc_enqueue()`, `sctp_sched_fc_dequeue()`, `sctp_sched_fc_dequeue_done()`, `sctp_sched_fc_sched_all()`, `sctp_sched_fc_unsched_all()`. WFQ differs mainly by `sctp_sched_wfq_set/get()` using `soute->fc_weight`; FC set/get are currently no-op.

Dependencies: uses per-stream extension fields `fc_list`, `fc_length`, `fc_weight`, and each stream’s `ext->outq`. Registered into the common scheduler table by `sctp_sched_ops_fc_init()` and `sctp_sched_ops_wfq_init()`.

Integration role: gives SCTP RFC 8260-style fair schedulers a sorted active-stream list on `stream->fc_list`, selecting streams by accumulated sent length normalized by weight.

Risks: `sctp_sched_fc_set/get()` returning no-op suggests plain FC currently ignores configurable weights entirely, while WFQ honors them. Ordering relies on list insertion with cross-multiplied comparisons; mistakes here change fairness globally. Overflow mitigation subtracts `U32_MAX >> 2` from all active lengths, which is approximate but intended to preserve relative order.

Study notes: focus on `fc_length` semantics: it is not queue depth but cumulative serviced bytes. Dequeue chooses the current stream or head of sorted active list; `dequeue_done()` updates service and repositions the stream.

## `sources/bpf-next/net/sctp/stream_sched_prio.c`
Purpose: priority-based outbound stream scheduler with round-robin among streams sharing the same priority.

Important symbols/configuration: `sctp_sched_prio_get_head()`, `sctp_sched_prio_set()`, `sctp_sched_prio_sched()`, `sctp_sched_prio_unsched()`, `sctp_sched_prio_dequeue()`, `sctp_sched_prio_dequeue_done()`. `struct sctp_stream_priorities` is the shared per-priority head with `prio`, `users`, `active`, `next`.

Dependencies: per-stream `ext->prio_head` and `ext->prio_list`, stream-global `stream->prio_list`, plus common scheduler framework registration via `sctp_sched_ops_prio_init()`.

Integration role: maintains a sorted list of active priority buckets and a cyclic next-stream pointer within each bucket. It lets the stack schedule higher-priority streams first while still rotating among equals.

Risks: shared `prio_head` objects are reference-counted and discovered by scanning both active priorities and initialized streams; misuse can leak or double-free. Scheduling/unscheduling logic mutates both stream-local and priority-head lists, so list integrity is critical. Priority comparison is ascending numeric order; callers need to know whether smaller means higher priority.

Study notes: read the `prio_head` lifecycle first. The design is effectively two-level scheduling: priority bucket selection, then per-bucket RR via `prio_head->next`.

## `sources/bpf-next/net/sctp/stream_sched_rr.c`
Purpose: simple round-robin outbound stream scheduler.

Important symbols/configuration: `sctp_sched_rr_sched()`, `sctp_sched_rr_unsched()`, `sctp_sched_rr_next_stream()`, `sctp_sched_rr_dequeue()`, `sctp_sched_rr_dequeue_done()`. Stream-global state is `stream->rr_list` plus `stream->rr_next`.

Dependencies: per-stream scheduler extension `ext->rr_list`, common scheduler callbacks and `out_curr` behavior from `stream_sched.c`.

Integration role: activates a stream when it has queued data and cycles among active streams after each completed message.

Risks: `set/get` are no-op, so there is no per-stream tuning. Correctness relies on only moving to the next stream when a whole message is done; that behavior is enforced upstream by `sctp_sched_dequeue_done()`. Unscheduling adjusts `rr_next`, so list edge cases matter when the active set shrinks to zero or one.

Study notes: this is the clearest scheduler to study first because it exposes the framework’s expectations with minimal extra policy state.

## `sources/bpf-next/net/sctp/sysctl.c`
Purpose: SCTP sysctl registration and custom proc handlers for per-netns and global SCTP tunables.

Important symbols/configuration: global tables `sctp_table[]` and `sctp_net_table[]`, registration helpers `sctp_sysctl_register()`, `sctp_sysctl_unregister()`, `sctp_sysctl_net_register()`, `sctp_sysctl_net_unregister()`. Custom handlers include `proc_sctp_do_hmac_alg()`, `_do_rto_min()`, `_do_rto_max()`, `_do_udp_port()`, `_do_alpha_beta()`, `_do_auth()`, `_do_probe_interval()`.

Dependencies: `init_net.sctp` defaults, per-net `struct net::sctp`, sysctl core helpers like `proc_dointvec_minmax`, and SCTP control socket / UDP encapsulation helpers (`sctp_udp_sock_stop/start`).

Integration role: exposes runtime kernel tuning knobs under `net/sctp`, with special handling when settings require consistency constraints or live socket/hook updates.

Risks: several handlers manually parse then commit values, so validation depends on `extra1/extra2` staying correctly patched in per-net copies. `proc_sctp_do_udp_port()` serializes updates with `sctp_sysctl_mutex` and restarts sockets; failures partially mutate state and then repair it, so error handling matters. The HMAC handler only accepts `"sha256"` and `"none"`.

Study notes: per-net registration duplicates the table and pointer-adjusts `.data` into the target namespace; that explains the index macros for fields whose min/max references must also be retargeted.

## `sources/bpf-next/net/sctp/transport.c`
Purpose: SCTP remote-path object management: allocation, timers, PMTU/PLPMTUD, congestion control, route caching, reference counting, and retransmission triggering.

Important symbols/configuration: lifecycle helpers `sctp_transport_new/free/put/hold`, timer reset helpers (`reset_t3_rtx`, `reset_hb_timer`, `reset_reconf_timer`, `reset_probe_timer`), PMTU functions (`sctp_transport_pmtu`, `sctp_transport_update_pmtu`, PLPMTUD state machine helpers), congestion control (`update_rto`, `raise_cwnd`, `lower_cwnd`, `burst_limited/reset`), and routing helpers (`route`, `dst_release`, `dst_confirm`).

Dependencies: per-net SCTP tunables, association state (`pathmtu`, `rto_*`, fast recovery flags), dst cache and AF-specific callbacks, timer event generators, outqueue retransmit logic, and PLPMTUD constants/helpers.

Integration role: represents one peer transport address inside an SCTP association and is the main unit for per-path health, RTT/RTO, cwnd, PMTU, and retransmission behavior.

Risks: heavy timer/refcount coupling; every successful `mod_timer()` on an inactive timer must pair with a later `sctp_transport_put()`. PLPMTUD has multiple states (`BASE/SEARCH/COMPLETE/ERROR`) with distinct transitions on probe success/failure/PTB reports, and wrong transitions would desync association PMTU. `sctp_transport_update_pmtu()` has separate paths for PLPMTUD-enabled and dst-driven PMTU changes.

Study notes: start with `sctp_transport_init()` for baseline fields, then read `update_rto()` and `raise/lower_cwnd()` for transport behavior. The PLPMTUD code is mostly self-contained and updates `pathmtu` via `sctp_assoc_sync_pmtu()`.

## `sources/bpf-next/net/sctp/tsnmap.c`
Purpose: bitmap-backed TSN tracking for receive-side duplicate detection, cumulative ACK advancement, gap ACK generation, skipping, and reneging.

Important symbols/configuration: `sctp_tsnmap_init/free/check/mark/skip/renege/pending/num_gabs`, plus internal helpers `sctp_tsnmap_update()`, `sctp_tsnmap_find_gap_ack()`, `sctp_tsnmap_grow()`. Core state: `base_tsn`, `cumulative_tsn_ack_point`, `max_tsn_seen`, `tsn_map`, `len`.

Dependencies: SCTP TSN comparison macros (`TSN_lt/lte`), bitmap helpers, and transport sack-generation side effect in `sctp_tsnmap_mark()`.

Integration role: foundational receive bookkeeping used by data delivery, SACK creation, forward-TSN processing, and partial-delivery logic.

Risks: wraparound-sensitive arithmetic is hidden behind TSN macros; direct arithmetic is still used for gaps and lengths, so bounds assumptions matter. `sctp_tsnmap_grow()` allocates with `GFP_ATOMIC` and caps at `SCTP_TSN_MAP_SIZE`; out-of-range TSNs become invalid rather than tracked. `sctp_tsnmap_skip()` can shift/zero the bitmap aggressively when forward progress jumps.

Study notes: the “no gaps and gap==0” fast path in `mark()` avoids touching the bitmap for in-order traffic. Gap ACK iteration is relative to cumulative ACK point, not raw TSN numbers.

## `sources/bpf-next/net/sctp/ulpevent.c`
Purpose: construction, ownership/accounting, metadata export, and destruction of SCTP ULP events for both notifications and received data.

Important symbols/configuration: event constructors such as `sctp_ulpevent_make_assoc_change()`, `_make_peer_addr_change()`, `_make_remote_error()`, `_make_send_failed[_event]()`, `_make_shutdown_event()`, `_make_adaptation_indication()`, `_make_rcvmsg()`, `_make_pdapi()`, `_make_authkey()`, `_make_sender_dry_event()`, `_make_stream_reset_event()`, `_make_assoc_reset_event()`, `_make_stream_change_event()`. Readout helpers include `read_sndrcvinfo()`, `read_rcvinfo()`, `read_nxtinfo()`.

Dependencies: SKB ownership/accounting, association refcounting, TSN marking via `sctp_tsnmap_mark()`, receive-window accounting, chunk references, and socket cmsg APIs.

Integration role: the common representation passed from SCTP internals into socket receive queues and notifications. It bridges wire chunks and user-space observable ancillary data/notifications.

Risks: data events clone or expand SKBs and recursively account for fragment lists; incorrect ownership handling would leak association refs or rwnd. `sctp_ulpevent_make_rcvmsg()` marks TSNs only after memory allocation succeeds, so receive/drop behavior depends on this ordering. Several notification constructors trim or pull protocol headers from copied SKBs, so length calculations are delicate.

Study notes: ownership is centralized in `sctp_ulpevent_set_owner()/release_owner()`; data vs notification teardown diverges in `sctp_ulpevent_free()`. `sctp_ulpevent_make_rcvmsg()` is the key entry point for normal data.

## `sources/bpf-next/net/sctp/ulpqueue.c`
Purpose: receive-side ULP queue manager for DATA chunks: reassembly, SSN-based ordered delivery, partial delivery, reneging under memory pressure, and delivery into socket queues.

Important symbols/configuration: `sctp_ulpq_init/free/flush`, `sctp_ulpq_tail_data()`, `sctp_ulpq_tail_event()`, `sctp_ulpq_partial_delivery()`, `sctp_ulpq_abort_pd()`, `sctp_ulpq_skip()`, `sctp_ulpq_renege()`, `sctp_make_reassembled_event()`, and the internal `reasm/order` helpers.

Dependencies: `ulpevent.c` for event creation/freeing, stream SSN helpers, TSN map state, socket receive queues and `sctp_sock` partial-delivery controls (`pd_mode`, `pd_lobby`, `frag_interleave`, `pd_point`).

Integration role: classic SCTP DATA receive path when interleaving is not enabled. It transforms wire-ordered fragments into application-visible messages while enforcing stream ordering and managing partial-delivery semantics across associations sharing a socket.

Risks: partial-delivery is tricky because socket-global and association-local PD state interact. Reneging frees queued events and rewinds TSN knowledge through `sctp_tsnmap_renege()`, so ordering of free vs map updates matters. `sctp_make_reassembled_event()` may copy the first fragment if the skb is cloned, which complicates ownership and fraglist handling.

Study notes: start with `sctp_ulpq_tail_data()` to see the pipeline: make event, reassemble, order, queue. Compare with `stream_interleave.c`, which replaces the ordering/reassembly logic for I-DATA associations.

## `sources/bpf-next/net/shaper/Makefile`
Purpose: build manifest for the net shaper subsystem.

Important symbols/configuration: `obj-y += shaper.o shaper_nl_gen.o` means the subsystem is always built into this tree subset, with one handwritten implementation file and one generated netlink bindings file.

Dependencies: the generated `shaper_nl_gen.c` must be present and consistent with the YAML netlink spec mentioned in comments there.

Integration role: minimal wiring so the generic netlink family and core shaper logic become part of `net/`.

Risks: no conditional build guard here, so availability is assumed by the surrounding kernel configuration. Regeneration drift between the spec and generated file is a maintenance concern, not visible in this Makefile itself.

Study notes: useful mainly to confirm there are only two compilation units in this subsystem subset.

## `sources/bpf-next/net/shaper/shaper.c`
Purpose: core net shaper generic-netlink subsystem. It manages per-netdevice shaper hierarchies, parsing/validation of shaper requests, transactional insert/group/delete flows, capability reporting, and cleanup on netdevice changes.

Important symbols/configuration: hierarchy state `struct net_shaper_hierarchy { struct xarray shapers; }`, context `struct net_shaper_nl_ctx`, handle/index converters, parsing helpers (`net_shaper_parse_handle/info/node/leaf`), transaction helpers (`net_shaper_pre_insert`, `net_shaper_commit`, `net_shaper_rollback`), operations (`net_shaper_nl_get/set/delete/group/cap_get_*`), and cleanup hooks (`net_shaper_flush_netdev`, `net_shaper_set_real_num_tx_queues`). Netlink family registration happens in `shaper_init()` via `subsys_initcall`.

Dependencies: generic netlink, `uapi/linux/net_shaper.h`, per-driver `net_shaper_ops` exposed via `netdev_ops`, `xarray`, netdevice ref/lock helpers, and generated helpers from `shaper_nl_gen.h`.

Integration role: generic framework that stores software-visible shaper topology and delegates hardware/application-specific behavior to device-provided `net_shaper_ops`. It also enforces handle semantics for scopes `NETDEV`, `NODE`, and `QUEUE`.

Risks: transactional behavior is subtle. `net_shaper_pre_insert()` creates tentative xarray entries marked `NET_SHAPER_NOT_VALID`; device op failures must call rollback or stale placeholders remain. Grouping can implicitly allocate `NODE` ids, relink parents, and delete orphan nodes later, so leaf counts (`shaper->leaves`) are correctness-critical. Some delete paths pass `extack == NULL`, so driver delete callbacks must tolerate that. RCU lookup plus xarray mutation means lifetime rules are important.

Study notes: understand handle encoding first: upper bits are scope, lower bits are id. Then read `__net_shaper_group()` and `__net_shaper_delete()`; they define most of the hierarchy semantics beyond simple CRUD.

## `sources/bpf-next/net/shaper/shaper_nl_gen.c`
Purpose: auto-generated generic-netlink glue for the net shaper family, including attribute policies and split-op registration.

Important symbols/configuration: `net_shaper_handle_nl_policy`, `net_shaper_leaf_info_nl_policy`, per-command policies for `GET`, `SET`, `DELETE`, `GROUP`, and `CAP_GET`, the `net_shaper_nl_ops[]` table, and the exported `net_shaper_nl_family`.

Dependencies: generated against `Documentation/netlink/specs/net_shaper.yaml`, includes `uapi/linux/net_shaper.h` and the handwritten hook declarations from `shaper_nl_gen.h`.

Integration role: binds user-space netlink commands and attribute validation to the handwritten implementations in `shaper.c`, including separate pre/post handlers for normal, write-locked, and dump paths.

Risks: generated policies enforce only structural/type constraints; semantic validation is deferred to `shaper.c`. `parallel_ops = true` means concurrency assumptions must be handled by the handwritten pre/post locking strategy.

Study notes: useful reference for the exact attribute sets each command accepts and for which commands require admin permission (`SET`, `DELETE`, `GROUP`).

## `sources/bpf-next/net/shaper/shaper_nl_gen.h`
Purpose: generated header declaring net shaper netlink policies, hook functions, and the generic-netlink family object.

Important symbols/configuration: extern declarations for the nested policies, pre/post doit/dumpit hooks, command handlers, and `extern struct genl_family net_shaper_nl_family`.

Dependencies: shared by `shaper.c` and generated code; includes netlink/genetlink and `uapi/linux/net_shaper.h`.

Integration role: the interface boundary between generated registration code and handwritten implementation.

Risks: must stay synchronized with the generated `.c` and the YAML spec; otherwise prototypes or attribute enum bounds can drift.

Study notes: mostly a map of which handlers exist; logic is elsewhere.

## `sources/bpf-next/net/smc/Kconfig`
Purpose: Kconfig entries for the SMC subsystem, its monitoring interface, and an eBPF handshake hook.

Important symbols/configuration: `config SMC`, `config SMC_DIAG`, and `config SMC_HS_CTRL_BPF`. `SMC` depends on `INET && INFINIBAND && DIBS`; `SMC_DIAG` depends on `SMC`; `SMC_HS_CTRL_BPF` depends on `SMC && BPF_JIT && BPF_SYSCALL` and defaults to `y`.

Dependencies: build-time feature gating for the `net/smc` objects listed in the Makefile, plus kernel config symbols for networking, RDMA, BPF JIT, and syscall exposure.

Integration role: controls whether the SMC socket family, diag tooling support, and handshake eBPF hook code are compiled.

Risks: the help text states behavior but there is no source here showing runtime enforcement. `SMC_HS_CTRL_BPF` defaulting to `y` means the hook code is enabled automatically whenever dependencies are met.

Study notes: the unusual `DIBS` dependency is notable and should be checked elsewhere in the tree when studying full build enablement.

## `sources/bpf-next/net/smc/Makefile`
Purpose: build manifest for SMC objects.

Important symbols/configuration: `obj-$(CONFIG_SMC) += smc.o`, `obj-$(CONFIG_SMC_DIAG) += smc_diag.o`, the `smc-y := ...` object list, conditional additions `smc-$(CONFIG_SYSCTL) += smc_sysctl.o` and `smc-$(CONFIG_SMC_HS_CTRL_BPF) += smc_hs_bpf.o`, plus `ccflags-y += -I$(src)`.

Dependencies: controlled directly by the Kconfig symbols above and by generic `CONFIG_SYSCTL`.

Integration role: defines the composition of the `smc.o` multi-object aggregate and opt-in subfeatures.

Risks: build composition is feature-sensitive; for this subset, the presence of `smc_hs_bpf.o` is entirely gated by `CONFIG_SMC_HS_CTRL_BPF`. The local include path implies internal headers are expected to be referenced with flat names.

Study notes: use this file to scope which implementation units belong to SMC core versus optional diag/sysctl/BPF features.

## `sources/bpf-next/net/sched/sch_sfq.c`
Purpose: implements the `sfq` qdisc, a stochastic fairness queue using hash-bucketed per-flow queues plus round-robin service with per-flow quantum.

Important symbols/configuration:
- `struct sfq_sched_data` is the core state: hash table `ht`, per-flow `slots`, depth chains `dep[]`, RED config `red_parms`, perturb timer, `quantum`, `limit`, `maxdepth`, `maxflows`.
- `SFQ_MAX_DEPTH`, `SFQ_MAX_FLOWS`, `SFQ_DEFAULT_HASH_DIVISOR` define hard scaling limits.
- `sfq_hash()` uses `skb_get_hash_perturb()` and a siphash key; `sfq_classify()` optionally overrides hash via tc filters.
- `sfq_enqueue()` handles RED marking/dropping, head-drop mode, per-flow queue limits, and global overlimit dropping via `sfq_drop()`.
- `sfq_dequeue()` enforces DRR-like service using `slot->allot` and `q->quantum`.

Dependencies:
- Heavy use of qdisc core (`pkt_sched.h`), tc classifier/block APIs, RED (`net/red.h`), skb list internals, timers, RCU.

Integration role:
- Registers `Qdisc_ops` as `"sfq"`, exposes class ops for bucket stats and filter block attachment, and periodically rehashes flows when perturbation is enabled.

Risks:
- Data structure is index-based, not pointer-based; invariants around `dep[]`, `ht[]`, `tail`, and `qlen` are easy to corrupt.
- `sfq_change()` updates limits/flags/timers but does not reallocate `ht`/`slots`; changed `divisor/maxflows` after init only alter logical limits.
- Rehash path manually preserves counters and can drop packets if no free slot or `maxdepth` is exceeded.

Study notes:
- Read `sfq_link()/sfq_unlink()/sfq_inc()/sfq_dec()` first; they maintain the depth buckets.
- Then trace `sfq_enqueue()` and `sfq_dequeue()` together to understand fairness and overlimit behavior.
- RED integration is per-slot backlog, not global queue backlog.

## `sources/bpf-next/net/sched/sch_skbprio.c`
Purpose: implements `skbprio`, a priority queueing discipline keyed directly by `skb->priority`, optimized for keeping high-priority packets under congestion.

Important symbols/configuration:
- `struct skbprio_sched_data` stores one `sk_buff_head` and `gnet_stats_queue` per priority, plus cached `highest_prio`/`lowest_prio`.
- `skbprio_enqueue()` admits when below `sch->limit`; when full, it drops from the tail of the currently lowest-priority queue if the new packet is higher priority.
- `calc_new_high_prio()` and `calc_new_low_prio()` rescan active queues when extremes empty.
- `skbprio_change()` only changes `sch->limit`.

Dependencies:
- qdisc core, skb queues, queue stats, `SKBPRIO_MAX_PRIORITY` from scheduler headers.

Integration role:
- Registers `"skbprio"` with class ops exposing per-priority stats as classes `1..SKBPRIO_MAX_PRIORITY`.

Risks:
- No fairness within a priority beyond FIFO.
- Priority range is truncated with `min(skb->priority, max_priority)`.
- Per-priority `qstats[].qlen` is passed to dump but never updated here; stats are backlog/drop-focused.

Study notes:
- Behavior is simplest if viewed as `N` FIFOs plus “evict from lowest priority on overflow”.
- The qdisc is classful only for stats/reporting, not hierarchical scheduling.

## `sources/bpf-next/net/sched/sch_taprio.c`
Purpose: implements `taprio`, a time-aware priority scheduler for TSN/802.1Qbv-style gate control lists, with software scheduling, txtime-assist, and full hardware offload modes.

Important symbols/configuration:
- `struct sched_entry` models one gate control list entry: `gate_mask`, `interval`, per-TC `gate_duration`, budgets, close times, and next txtime.
- `struct sched_gate_list` holds an entire schedule: entries list, `base_time`, `cycle_time`, `cycle_time_extension`, per-TC `max_open_gate_duration/max_sdu/max_frm_len`.
- `struct taprio_sched` tracks child qdiscs per TXQ, current/admin/oper schedules, hrtimer state, offload flags, per-TC queue mapping, and link-speed-derived `picos_per_byte`.
- `taprio_change()` is the main control path: parse netlink config, optionally update mqprio mapping, build new admin schedule, validate clock/flags/TC entries, compute SDU limits, enable/disable offload, and activate/admin-swap schedules.
- Dequeue path splits by environment: `taprio_dequeue_tc_priority()` for correct mqprio behavior, `taprio_dequeue_txq_priority()` for broken drivers; `advance_sched()` rotates schedule entries on hrtimer expiration.

Dependencies:
- qdisc core, mqprio helper library, ethtool capabilities, netdevice TC setup/offload API, hrtimers, RCU, GSO segmentation, TCP timestamp fields, netlink policy parsing.

Integration role:
- Root-only qdisc for multiqueue devices; can either sit above per-TXQ child qdiscs in software or configure hardware offload through `ndo_setup_tc(TC_SETUP_QDISC_TAPRIO, ...)`.
- Also registers a netdevice notifier to recompute timing-derived queue SDU limits on link changes.

Risks:
- Concurrency is nontrivial: schedule pointers are RCU-protected, current entry updates use `current_entry_lock`, enqueue/dequeue and admin/oper swaps interact with timers.
- Correctness depends on consistent clock domain handling (`clockid`, `tk_offset`, PHC assumptions in full offload).
- Size-table absence reduces accuracy of dynamic frame-length limits; code emits extack warning only.
- Broken mqprio handling is driver-capability sensitive and changes dequeue semantics materially.

Study notes:
- Read in this order: data structures, `parse_taprio_schedule()`, `advance_sched()`, `get_packet_txtime()`, then enqueue/dequeue.
- Distinguish the three modes clearly:
  - software gating: hrtimer-driven dequeue enforcement
  - txtime-assist: software computes `skb->tstamp`
  - full offload: driver owns schedule execution

## `sources/bpf-next/net/sched/sch_tbf.c`
Purpose: implements `tbf`, a token bucket filter qdisc for rate limiting, optionally with a peak-rate bucket and an inner child qdisc.

Important symbols/configuration:
- `struct tbf_sched_data` stores token state (`tokens`, `ptokens`, `t_c`), rate configs (`rate`, `peak`), burst/mtu timing limits, inner qdisc, and watchdog.
- `psched_ns_t2l()` and `psched_l2t_ns()` convert between byte lengths and time under configured rates.
- `tbf_change()` parses `TCA_TBF_*` netlink attrs, builds `psched_ratecfg`, derives `buffer`, `mtu`, `max_size`, updates/creates default fifo child, resets token state, and notifies offload.
- `tbf_dequeue()` peeks child head, refills tokens based on elapsed time, transmits if both steady-state and peak tokens allow, else arms watchdog for the deficit.
- `tbf_segment()` handles oversized GSO packets by segmenting before enqueue to child.

Dependencies:
- qdisc core, generic scheduler, watchdog timers, netlink, GSO helpers, qdisc offload helpers.

Integration role:
- Registers `"tbf"` as a classful qdisc with one child class; default child is a `bfifo`.
- Supports device offload through `TC_SETUP_QDISC_TBF`.

Risks:
- TBF is strictly head-of-line; shorter later packets are intentionally not considered when head packet cannot yet transmit.
- `limit` only controls the default fifo child; replacing the inner qdisc weakens that limit semantics.
- Rate precision depends on timer resolution and byte/time conversions.

Study notes:
- Separate “rate shaping” state from “queueing” state: the child qdisc holds packets, TBF only gates dequeue.
- Peak-rate logic is optional; `tbf_peak_present()` is the fast check.

## `sources/bpf-next/net/sched/sch_teql.c`
Purpose: implements TEQL, a “true/trivial link equalizer” that creates synthetic `teqlN` master devices and matching qdiscs to round-robin traffic over multiple slave netdevices.

Important symbols/configuration:
- `struct teql_master` represents the virtual equalizer device plus slave qdisc ring and aggregate TX stats.
- `struct teql_sched_data` is per-slave-qdisc state: local skb queue, backpointer to master, and next-slave link.
- `teql_qdisc_init()` attaches a slave qdisc to a master, validates root-only use and device compatibility, and splices it into the circular slave list.
- `teql_master_xmit()` is the core transmit path: walk slave qdiscs, resolve neighbour/header state, try TX queue locking and transmit on an eligible slave, otherwise stop or drop.
- `teql_init()` allocates `max_equalizers` virtual devices and dynamically registers one qdisc ops table per device name.

Dependencies:
- netdevice core, neighbour/dst resolution, qdisc core, module param support, per-device queue state.

Integration role:
- Unlike normal qdiscs, this couples a qdisc implementation with creation of virtual master netdevices (`teql%d`).
- Slave devices are configured by attaching the master-named qdisc as their root.

Risks:
- Manual circular-list management over qdiscs is fragile.
- Neighbor/header resolution paths can return “retry later” semantics and drive unusual control flow.
- Behavior assumes active real devices that provide proper TX busy/EOI behavior; comments explicitly exclude some virtual-device cases.

Study notes:
- Understand the split architecture:
  - slave root qdiscs buffer packets
  - master virtual netdevice schedules and transmits across slaves
- `teql_master_xmit()` is the main function to study; the qdisc half is small.

## `sources/bpf-next/net/sctp/Kconfig`
Purpose: defines kernel configuration for SCTP core support, debugging, default cookie HMAC policy, and socket diagnostics.

Important symbols/configuration:
- `IP_SCTP` is the main tristate; depends on `INET` and selects SHA1/SHA256 crypto libs, CRC32C, and UDP tunnel support.
- `SCTP_DBG_OBJCNT` enables `/proc/net/sctp/sctp_dbg_objcnt`.
- Choice block selects default cookie authentication method: `SCTP_DEFAULT_COOKIE_HMAC_SHA256` or `..._NONE`.
- `INET_SCTP_DIAG` is enabled with `INET_DIAG`.

Dependencies:
- Core IP stack, crypto libs, procfs, inet_diag.

Integration role:
- Controls which SCTP source objects are compiled and which auth/debug features are reachable at runtime.

Risks:
- `..._NONE` weakens cookie authentication default.
- Debug object counting adds instrumentation and proc exposure.

Study notes:
- Map these symbols directly to conditional objects in `net/sctp/Makefile`.

## `sources/bpf-next/net/sctp/Makefile`
Purpose: declares how SCTP core and diag objects are built.

Important symbols/configuration:
- `obj-$(CONFIG_IP_SCTP) += sctp.o`
- `sctp-y` lists the core SCTP object files, including state machine, protocol, socket, auth, offload, stream schedulers, and interleaving support.
- `obj-$(CONFIG_INET_SCTP_DIAG) += sctp_diag.o`, with `sctp_diag-y := diag.o`.
- Optional pieces:
  - `sctp-$(CONFIG_SCTP_DBG_OBJCNT) += objcnt.o`
  - `sctp-$(CONFIG_PROC_FS) += proc.o`
  - `sctp-$(CONFIG_SYSCTL) += sysctl.o`
  - `sctp-$(subst m,y,$(CONFIG_IPV6)) += ipv6.o`

Dependencies:
- Kbuild symbol expansion and conditional compilation.

Integration role:
- Shows module boundaries: most SCTP code links into `sctp.o`; diagnostics are separate.

Risks:
- IPv6 object inclusion uses `$(subst m,y,...)`, so module/built-in handling is normalized.
- Feature reachability depends on Kconfig; static analysis must track these guards.

Study notes:
- Useful as an index for the subsystem’s internal layering and optional compilation units.

## `sources/bpf-next/net/sctp/associola.c`
Purpose: implements the SCTP association object lifecycle and much of its per-association state management: initialization, transport membership, timers, PMTU, rwnd, migration, and ASCONF bookkeeping.

Important symbols/configuration:
- `sctp_association_init()/new()/free()/destroy()` manage creation, reference counts, timers, queues, stream setup, AUTH material, and teardown.
- `sctp_assoc_add_peer()/rm_peer()/lookup_paddr()` manage per-association transports and update primary/active/retransmission path pointers.
- `sctp_assoc_control_transport()`, `sctp_select_active_and_retran_path()`, and `sctp_assoc_update_retran_path()` implement path state transitions and path selection policy.
- `sctp_assoc_bh_rcv()` is the association-level input workqueue handler feeding chunks through `sctp_do_sm()`.
- `sctp_assoc_rwnd_increase()/decrease()` manage advertised receive window and window-update SACK generation.
- `sctp_assoc_set_bind_addr_from_ep()/..._from_cookie()` populate local bind addresses from endpoint or COOKIE data.

Dependencies:
- Central SCTP headers and state machine, endpoint/transport/chunk/stream/auth/outqueue/inqueue/ulpqueue/TSN map helpers, timers, IDR, socket state.

Integration role:
- This is the core ownership node between endpoint and transports; other SCTP modules hang off the association object extensively.
- Many socket options are copied from `struct sctp_sock` into association defaults here.

Risks:
- Extensive lifetime coupling: endpoint refs, socket refs, timers, RCU transport list removal, and per-chunk transport pointers.
- Path-selection behavior mixes RFC requirements with Linux-specific heuristics (`score`, error count, `last_time_heard`).
- Association update/restart logic mutates state deeply; partial failure here can leave mixed old/new transport state.

Study notes:
- Read lifecycle first, then peer-path management, then receive-window logic.
- Track these pointer roles carefully: `primary_path`, `active_path`, `retran_path`, `last_data_from`.

## `sources/bpf-next/net/sctp/auth.c`
Purpose: implements SCTP-AUTH support: HMAC capability tables, shared key storage, association secret derivation, AUTH-chunk MAC calculation, and endpoint/association key management APIs.

Important symbols/configuration:
- `sctp_hmac_list[]` encodes supported IDs and digest sizes; only SHA-1 and SHA-256 are usable here.
- `struct sctp_auth_bytes` and `struct sctp_shared_key` are refcounted key containers.
- `sctp_auth_make_*_vector()` and `sctp_auth_asoc_create_secret()` implement RFC-style association secret derivation from endpoint shared key plus local/peer RANDOM+CHUNKS+HMAC vectors.
- `sctp_auth_asoc_init_active_key()` installs the derived association key and retrofits queued chunks requiring AUTH.
- `sctp_auth_calculate_hmac()` computes AUTH chunk MAC over the AUTH header/body and following chunks.
- Endpoint/association management API: `sctp_auth_set_key()`, `sctp_auth_set_active_key()`, `sctp_auth_del_key_id()`, `sctp_auth_deact_key_id()`, `sctp_auth_init()/free()`.

Dependencies:
- Kernel crypto SHA1/SHA256 helpers, SCTP auth/chunk/event structures, list/refcount utilities.

Integration role:
- Consumed during endpoint/association setup and during send/receive path checks for authenticated chunk types.
- Kconfig-selected crypto dependencies map directly to this file.

Risks:
- Key lifetime is subtle: shared keys are refcounted and association secrets may be derived transiently for non-active key IDs.
- HMAC ID validation is table-driven; unsupported IDs must be filtered carefully.
- `sctp_auth_compare_vectors()` follows RFC numeric comparison semantics, not simple length/lexicographic comparison.

Study notes:
- Distinguish:
  - endpoint shared keys
  - association shared secret
  - negotiated/default HMAC algorithm
  - per-chunk AUTH requirement checks (`send_cid` vs `recv_cid`)

## `sources/bpf-next/net/sctp/bind_addr.c`
Purpose: manages SCTP bind-address collections for endpoints and associations, including copy/duplication, scope filtering, raw parameter serialization, conflict checks, and wildcard handling.

Important symbols/configuration:
- `struct sctp_bind_addr` holds a shared port plus address list of `sctp_sockaddr_entry`.
- `sctp_bind_addr_copy()` copies only addresses valid for a requested scope and address-family policy, with NAT-oriented fallback from global to link scope.
- `sctp_add_bind_addr()/del_bind_addr()/bind_addr_free()` manage list membership and RCU-safe deletion.
- `sctp_bind_addrs_to_raw()` and `sctp_raw_to_bind_addrs()` convert between list form and SCTP INIT/COOKIE address parameters.
- Matching helpers: `sctp_bind_addr_match()`, `..._conflict()`, `..._state()`, `sctp_find_unmatch_addr()`, `sctp_is_any()`, `sctp_in_scope()`, `sctp_scope()`.

Dependencies:
- SCTP AF abstraction, socket/network scope policy, IPv4/IPv6 support, RCU list iteration.

Integration role:
- Used by endpoint creation, association initialization/update, cookie processing, and address-conflict/bind validation paths.

Risks:
- Address matching semantics depend on socket family and SCTP PF ops; wildcard behavior is intentional and nontrivial.
- Serialization/deserialization depends on parameter-family dispatch; malformed raw params return `-EINVAL`.
- Scope filtering behavior changes with `net->sctp.scope_policy`.

Study notes:
- Treat this as address-set policy logic, not just list utilities.
- `sctp_copy_one_addr()` is the key bridge between scope rules and actual list population.

## `sources/bpf-next/net/sctp/chunk.c`
Purpose: implements SCTP outbound message/chunk aggregation and fragmentation support around `struct sctp_datamsg`.

Important symbols/configuration:
- `sctp_datamsg_new()/put()/destroy()/free()` manage refcounted message containers whose `chunks` list holds fragmented DATA chunks.
- `sctp_datamsg_from_user()` fragments user payload from `iov_iter` into DATA chunks using association frag point, AUTH overhead, SACK bundling heuristics, cookie-echo reserve, and per-message expiry policy.
- `sctp_chunk_abandoned()` evaluates PR-SCTP abandonment policies: TTL, RTX, and default timed expiry.
- `sctp_chunk_fail()` marks the entire message as failed with a send error.

Dependencies:
- SCTP stream interface for `make_datafrag`, AUTH helpers, user-copy into chunks, PR-SCTP policy macros, ULP event generation.

Integration role:
- Bridges userspace send semantics into transport-ready DATA chunk lists and later feeds send-failure notifications when teardown occurs.

Risks:
- Fragment sizing depends on current `frag_point`; fallback to minimum fragment point only logs a warning.
- AUTH overhead reduces payload room dynamically; wrong assumptions here would mis-size chunks.
- Message-level failure propagates across all fragments during destruction.

Study notes:
- The unit of reliability/user notification is the datamsg, not an individual chunk.
- First-fragment sizing deliberately reserves headroom for piggyback control chunks.

## `sources/bpf-next/net/sctp/debug.c`
Purpose: provides string tables and lookup helpers for SCTP debug names: chunk IDs, states, event types, primitives, “other” events, and timers.

Important symbols/configuration:
- `sctp_cname()`, `sctp_pname()`, `sctp_oname()`, `sctp_tname()` convert subtype unions to readable names.
- `sctp_state_tbl`, `sctp_evttype_tbl`, `sctp_status_tbl` expose state-machine-readable labels.
- `BUILD_BUG_ON` in `sctp_tname()` checks timer enum/table consistency.

Dependencies:
- Only SCTP public enums/types.

Integration role:
- Used by debug/logging paths elsewhere in the SCTP subsystem.

Risks:
- Table drift against enum values would break diagnostics; only timer table has an explicit build-time size check here.

Study notes:
- Small file, but useful when reading state-machine traces.

## `sources/bpf-next/net/sctp/diag.c`
Purpose: implements SOCK_DIAG/inet_diag export for SCTP endpoints and associations.

Important symbols/configuration:
- `inet_sctp_diag_fill()` is the main encoder for a netlink diag record, adding `inet_diag_msg`, memory info, SCTP info, local/peer addresses, congestion name, and optional offload stats.
- `inet_diag_msg_sctpasoc_fill()`, `..._sctpladdrs_fill()`, `..._sctpaddrs_fill()` format association basics and address arrays.
- Dump walkers:
  - `sctp_diag_dump_one()` resolves a single association lookup via transport tables.
  - `sctp_diag_dump()` streams listening endpoints first, then associations by transport traversal.
- `sctp_diag_handler` registers SCTP as `idiag_type = IPPROTO_SCTP`.

Dependencies:
- inet_diag/sock_diag core, SCTP endpoint/association/transport iterators, netlink attribute builders.

Integration role:
- Exposes SCTP socket and association state to userland diagnostics tools over `NETLINK_SOCK_DIAG`.

Risks:
- Dump logic uses callback args as traversal state; easy to misread and fragile to modify.
- Association dumps may emit endpoint info plus multiple association records depending on callback state.
- Address attributes reserve based on current counts; failure returns `-EMSGSIZE`.

Study notes:
- Separate endpoint-only (`LISTEN`) reporting from association reporting.
- Useful to correlate with `struct sctp_info` consumers in userspace.

## `sources/bpf-next/net/sctp/endpointola.c`
Purpose: implements the SCTP endpoint abstraction: initialization, lifetime, association list ownership, endpoint-level receive processing, and lookup helpers.

Important symbols/configuration:
- `sctp_endpoint_init()/new()/free()/destroy()` configure auth/addip/prsctp/reconf/ECN flags from per-net settings, initialize input queue and bind-address state, generate cookie auth key, create null shared key, and own the socket ref.
- `sctp_endpoint_add_asoc()` links non-temporary associations and updates TCP-style accept backlog accounting.
- `sctp_endpoint_bh_rcv()` is the endpoint-level work handler for chunks before an association exists or when association lookup must be retried.
- `sctp_endpoint_is_match()`, `sctp_endpoint_lookup_assoc()`, and `sctp_endpoint_is_peeled_off()` support endpoint/association demux.
- `gen_cookie_auth_key()` prepares the per-endpoint cookie HMAC key using SHA-256 precomputation.

Dependencies:
- SCTP auth, bind-address, endpoint hash/port allocation, input queue, socket callbacks, random/HMAC helpers, transport lookup.

Integration role:
- Endpoint is the socket-scoped anchor object below `struct sock` and above associations.
- This file wires SCTP-specific socket callbacks (`sk_data_ready`, `sk_write_space`) and base receive queue behavior.

Risks:
- Destruction is RCU-delayed and intertwined with socket and port-hash teardown.
- Endpoint receive path can create/find associations mid-stream, especially around AUTH and COOKIE-ECHO handling.
- Null shared-key setup is mandatory for AUTH-capable endpoints.

Study notes:
- Compare `sctp_endpoint_bh_rcv()` with `sctp_assoc_bh_rcv()` in `associola.c`; the former handles pre-association demux, the latter handles established association chunk processing.

## `sources/bpf-next/include/net/rtnetlink.h`
- Purpose: public kernel networking header for rtnetlink message registration and link/address-family extension points; defines the handler ABI used by netlink control paths.
- Important symbols: `rtnl_doit_func`/`rtnl_dumpit_func`, `struct rtnl_msg_handler`, `enum rtnl_link_flags`, `enum rtnl_kinds`, `struct rtnl_newlink_params`, `struct rtnl_link_ops`, `struct rtnl_af_ops`, and helpers like `rtnl_msgtype_kind()`, `rtnl_msg_family()`, `rtnl_newlink_link_net()`.
- Dependencies/integration: builds on `linux/rtnetlink.h`, `net/netlink.h`, `linux/srcu.h`; link drivers and address-family modules register via `rtnl_link_register()` / `rtnl_af_register()`, while generic rtnetlink core consumes the callback tables.
- Risks: many callbacks are lock/lifetime sensitive (`RTNL`, `SRCU`, per-net behavior, module ownership); netns selection is subtle (`src_net`, `link_net`, `peer_net`) and compatibility comments show callers may legally diverge.
- Study notes: read this as the contract layer above netdevice-specific implementations; the `*_size`/`fill_*` pairs describe dump ABI surface, and `MODULE_ALIAS_RTNL_LINK(kind)` shows how link kinds map to loadable modules.

## `sources/bpf-next/include/net/rtnh.h`
- Purpose: tiny helper header for iterating and validating `struct rtnexthop` blocks inside rtnetlink route attributes.
- Important symbols: `rtnh_ok()`, `rtnh_next()`, `rtnh_attrs()`, `rtnh_attrlen()`.
- Dependencies/integration: depends on `linux/rtnetlink.h` layout and `NLA_ALIGN` rules from netlink headers; intended for route parsing code.
- Risks: all helpers assume caller maintains correct `remaining` length accounting; misuse can walk misaligned or truncated nested route attributes.
- Study notes: this is essentially the `nlattr`-style iterator API for next-hop arrays.

## `sources/bpf-next/include/net/sch_generic.h`
- Purpose: core traffic control/qdisc classifier header; defines queue disciplines, class operations, classifier ops, statistics helpers, offload hooks, and many fast-path inlines.
- Important symbols: `struct Qdisc`, `struct Qdisc_ops`, `struct Qdisc_class_ops`, `struct tcf_proto_ops`, `struct tcf_chain`, `struct tcf_block`, `struct qdisc_skb_cb`, `struct mini_Qdisc`, plus state/flag enums such as `TCQ_F_*`, `QDISC_STATE_*`, `TCF_PROTO_OPS_DOIT_UNLOCKED`.
- Dependencies/integration: ties together netdevice TX queues, rtnetlink, generic stats, BPF/flow offload, RCU, per-CPU accounting, and optional hardware offload (`CONFIG_NET_SCHED`, `flow_setup_cb_t`).
- Risks: this header exposes heavy concurrency semantics in inline code: lockless qdiscs, `seqlock` vs root lock, memory barriers in `qdisc_run_begin/end()`, per-CPU stats vs shared stats, deferred frees, and RCU dereferences. Small flag mistakes can break queue accounting or scheduling correctness.
- Study notes: treat `Qdisc` as both policy object and queue container. The most valuable reading paths are: enqueue/dequeue/stat helpers, qdisc lifecycle APIs, then classifier/block structures. Many inline helpers encode invariants more clearly than external docs.

## `sources/bpf-next/include/net/sch_priv.h`
- Purpose: private companion header for multiqueue qdisc support.
- Important symbols: `struct mq_sched` and the `mq_*` helper prototypes (`mq_init_common`, `mq_attach`, `mq_leaf`, `mq_walk`, etc.).
- Dependencies/integration: directly depends on `sch_generic.h`; intended for internal qdisc implementations such as `mq`/`mqprio`-style schedulers rather than generic consumers.
- Risks: class lookup/dump helpers imply shared assumptions about class IDs and per-queue child qdiscs; incorrect use would desynchronize user-visible class hierarchy from queue layout.
- Study notes: use this together with `Qdisc_class_ops` in `sch_generic.h`; it is a narrow support API, not a standalone subsystem.

## `sources/bpf-next/include/net/scm.h`
- Purpose: ancillary data / SCM credential and file-descriptor passing support for sockets.
- Important symbols: `SCM_MAX_FD`, `struct scm_creds`, `struct scm_fp_list`, `struct scm_cookie`, and helpers `scm_set_cred()`, `scm_destroy()`, `scm_send()`, `scm_recv_one_fd()`.
- Dependencies/integration: integrates VFS file references, task credentials, pid refs, optional UNIX-socket graph tracking under `CONFIG_UNIX`, and LSM security labels under `CONFIG_SECURITY_NETWORK`.
- Risks: lifetime/refcount handling is central: `pid` refs, passed file refs, optional inflight UNIX bookkeeping. `scm_send()` zeroes and seeds credentials conditionally; callers must pair receive/destroy paths correctly.
- Study notes: `scm_cookie` is the transient parse/result object, while `scm_fp_list` is the refcounted descriptor bundle. The config guards show which parts are generic vs UNIX/LSM-specific.

## `sources/bpf-next/include/net/sctp/auth.h`
- Purpose: SCTP authentication definitions for shared keys, HMAC metadata, and auth-related association/endpoint APIs.
- Important symbols: `struct sctp_hmac`, `struct sctp_auth_bytes`, `struct sctp_shared_key`, `sctp_auth_key_hold()`, and the `sctp_auth_*` API set for key management, HMAC selection, chunk auth checks, and active-key control.
- Dependencies/integration: depends on SCTP core types (`sctp_endpoint`, `sctp_association`) plus Linux refcount/list infrastructure; used by association setup, chunk generation, and socket options.
- Risks: key material is refcounted and shared across endpoint/association scope; active/deactivated key IDs and per-association copies must stay coherent. Auth policy is split across endpoint defaults and peer-negotiated state.
- Study notes: this header defines the ownership model more than the crypto implementation; `sctp_auth_bytes` is the reusable key blob, `sctp_shared_key` adds ID/lifecycle metadata.

## `sources/bpf-next/include/net/sctp/checksum.h`
- Purpose: inline SCTP checksum computation helper.
- Important symbols: `sctp_compute_cksum()`.
- Dependencies/integration: uses `struct sctphdr` from `linux/sctp.h` and `skb_crc32c()` over the packet payload; temporarily zeroes the SCTP checksum field per protocol requirements.
- Risks: directly mutates the packet header while computing, then restores it; caller must provide a valid offset into writable skb data.
- Study notes: this is a minimal but protocol-critical helper; useful when tracing checksum generation paths or checksum-disable behavior elsewhere.

## `sources/bpf-next/include/net/sctp/command.h`
- Purpose: command-object layer for SCTP state machine side effects.
- Important symbols: `enum sctp_verb`, `union sctp_arg`, `SCTP_ARG_CONSTRUCTOR` macros generating typed constructors, `struct sctp_cmd`, `struct sctp_cmd_seq`, and helpers `sctp_init_cmd_seq()`, `sctp_add_cmd_sf()`, `sctp_next_cmd()`.
- Dependencies/integration: depends on SCTP state and core structs via `constants.h` and `structs.h`; state functions enqueue verbs, later execution code interprets them.
- Risks: fixed command buffer size (`SCTP_MAX_NUM_COMMANDS`) means overflow is a hard `BUG_ON`; union typing is manual and relies on matching verb/object conventions.
- Study notes: this is a classic separation-of-decision-from-effect design. Read it with `sm.h`: state functions return dispositions and emit command sequences instead of performing every action inline.

## `sources/bpf-next/include/net/sctp/constants.h`
- Purpose: central SCTP protocol constants, enums, limits, timers, retransmission reasons, auth constants, and state-machine subtype helpers.
- Important symbols: event/state enums (`sctp_event_type`, `sctp_event_timeout`, `sctp_state`, `sctp_sock_state`), subtype constructors (`SCTP_ST_*`), TSN map sizing constants, timer defaults, PMTU constants, auth HMAC IDs, retransmit/cwnd enums.
- Dependencies/integration: shared across essentially all SCTP headers and implementation files; also maps kernel state to UAPI expectations in some places.
- Risks: many protocol assumptions are encoded numerically here. Changing values affects wire behavior, timer semantics, TSN gap capacity, and userspace compatibility.
- Study notes: this is the SCTP “vocabulary” header. The comments are unusually informative and worth keeping with the numeric definitions.

## `sources/bpf-next/include/net/sctp/sctp.h`
- Purpose: top-level SCTP subsystem header exposing cross-file APIs, globals, stats hooks, utility inlines, IPv6 stubs, and general subsystem entry points.
- Important symbols: protocol/socket/input/output function prototypes, SNMP macros (`SCTP_INC_STATS`), SCTP MIB enum, debug object-count macros, helpers like `sctp_assoc2id()`, `sctp_assoc_to_state()`, address-family converters, PMTU helpers, and PLPMTUD control helpers on transports.
- Dependencies/integration: includes `structs.h` and `constants.h`, plus broad kernel socket/network infrastructure; acts as a façade over protocol.c, socket.c, input.c, stream.c, and IPv6-specific pieces.
- Risks: many helpers assume fully initialized association/transport/socket internals; some embed compatibility adjustments (`sctp_assoc_to_state()` adds UAPI offset). PMTU/PLPMTUD helpers mutate transport state inline.
- Study notes: use this as the subsystem map. It tells you which source files own which behaviors and which operations are globally visible.

## `sources/bpf-next/include/net/sctp/sm.h`
- Purpose: SCTP state-machine interface and chunk-construction API.
- Important symbols: `enum sctp_disposition`, `sctp_state_fn_t`, `struct sctp_sm_table_entry`, dozens of `sctp_sf_*` state-function prototypes, `sctp_sm_lookup_event()`, `sctp_do_sm()`, chunk builders like `sctp_make_init()`, `sctp_make_abort()`, `sctp_make_auth()`, and inline protocol checks like `sctp_vtag_verify()`.
- Dependencies/integration: sits directly on top of `command.h` and `sctp.h`; event dispatch consults tables here, state functions emit commands defined in `command.h`, and chunk builders feed outbound queues.
- Risks: correctness depends on protocol-specific acceptance logic, especially verification tag checks, timer dispatch, and event/state table coverage. This is a dense behavioral boundary.
- Study notes: separate the file mentally into three layers: dispatch/types, state-function prototypes, and chunk/convenience helpers. The inline TSN/MID comparison macros encode wraparound-safe ordering rules.

## `sources/bpf-next/include/net/sctp/stream_interleave.h`
- Purpose: interface for SCTP interleaving/ndata stream processing.
- Important symbols: `struct sctp_stream_interleave` with callbacks for `(I-)DATA` creation/validation/delivery and `(I-)FORWARD-TSN` generation/handling, plus `sctp_stream_interleave_init()`.
- Dependencies/integration: plugs into `struct sctp_stream` and ULP/outqueue processing; RFC draft note indicates this is the strategy object for classic DATA vs interleaved I-DATA behavior.
- Risks: callback table spans both TX and RX paths, so mismatched initialization would affect fragmentation, numbering, delivery ordering, and forward TSN handling.
- Study notes: this is a behavior-vtable, not storage. Read it together with stream fields in `structs.h`.

## `sources/bpf-next/include/net/sctp/stream_sched.h`
- Purpose: interface for SCTP outbound stream schedulers.
- Important symbols: `struct sctp_sched_ops` with per-stream property ops, init/free hooks, enqueue/dequeue hooks, and scheduler registration APIs (`sctp_sched_ops_register`, `*_prio_init`, `*_rr_init`, `*_fc_init`, `*_wfq_init`).
- Dependencies/integration: used by `struct sctp_outq` and `struct sctp_stream`; supports selecting scheduler type and per-stream scheduler values on associations.
- Risks: scheduler hooks affect fairness, ordering, and backlog semantics. API mixes stream lifecycle with runtime dequeue behavior, so implementations must honor both.
- Study notes: the header exposes a pluggable scheduling framework rather than one algorithm. Compare with stream extension fields in `structs.h` to see scheduler-specific storage.

## `sources/bpf-next/include/net/sctp/structs.h`
- Purpose: the core SCTP data-model header; defines nearly all major runtime objects and their relationships.
- Important symbols: `union sctp_addr`, global `sctp_globals`, `struct sctp_sock`, `sctp_cookie`, `sctp_chunk`, `sctp_packet`, `sctp_transport`, `sctp_inq`, `sctp_outq`, `sctp_bind_addr`, `sctp_endpoint`, `sctp_stream`, `sctp_association`, plus many helper macros and lifecycle/function prototypes.
- Dependencies/integration: pulls in auth, TSN map, ULP event/queue, interleave, generic radix tree, skb, routing, crypto, timers, and protocol headers. This is the central shared ABI inside the SCTP implementation.
- Risks: very high complexity and dense lifetime coupling: refcounts, timers, per-association/transport state, queues, peer capability bits, ADDIP/AUTH/RECONF/PR-SCTP/PLPMTUD state, and packed wire-derived storage all coexist. Many unions and bitfields are context-sensitive.
- Study notes: read in layers: socket/endpoint, packet/chunk, transport, stream, association. The comments are effectively the subsystem design doc and often map fields back to RFC concepts.

## `sources/bpf-next/include/net/sctp/tsnmap.h`
- Purpose: receive-side TSN tracking API for out-of-order data and SACK generation.
- Important symbols: `struct sctp_tsnmap`, `struct sctp_tsnmap_iter`, `sctp_tsnmap_init()`, `check()`, `mark()`, `skip()`, `renege()`, gap/dup helpers, and inline accessors for CTSN/max-seen/dup array.
- Dependencies/integration: depends on SCTP constants and transport type; association peer state embeds a `sctp_tsnmap`.
- Risks: wraparound-aware TSN accounting and fixed tracking size are subtle; duplicate bookkeeping is intentionally capped (`SCTP_MAX_DUP_TSNS`), and invalid TSNs can be “too large to track”.
- Study notes: this is the concrete implementation boundary for the RFC “mapping array” concept referenced throughout association comments.

## `sources/bpf-next/include/net/sctp/ulpevent.h`
- Purpose: compact event payload format used to hand SCTP data/notifications upward to sockets/ULP.
- Important symbols: packed `struct sctp_ulpevent`, `sctp_event2skb()`, `sctp_skb2event()`, constructors like `sctp_ulpevent_make_assoc_change()`, `*_make_rcvmsg()`, `*_make_send_failed_event()`, metadata readers, and notification subscription helpers.
- Dependencies/integration: stored in `skb->cb`, so tightly coupled to skb memory layout and socket receive paths; works with association/chunk objects and notification subscription bits.
- Risks: structure-size pressure is explicit in comments; adding fields can break the skb control-buffer contract. Notification enable/disable logic depends on UAPI type ranges.
- Study notes: this is a transport-specific overlay on generic skb delivery. The packed layout and helper conversions are the important constraints.

## `sources/bpf-next/include/net/sctp/ulpqueue.h`
- Purpose: upper-layer protocol queue interface for SCTP reassembly, ordering, partial delivery, and event propagation.
- Important symbols: `struct sctp_ulpq` with `reasm`, `reasm_uo`, and `lobby` queues; APIs like `sctp_ulpq_tail_data()`, `tail_event()`, `renege()`, `partial_delivery()`, `abort_pd()`, `skip()`, `reasm_flushtsn()`.
- Dependencies/integration: hangs off `struct sctp_association`; consumes chunks/events and bridges SCTP core to socket receive semantics.
- Risks: ordered vs unordered queues and partial-delivery state (`pd_mode`) are easy places for edge-condition bugs, especially under memory pressure or reneging.
- Study notes: this is the receive-side counterpart to `sctp_outq`; combine with `ulpevent.h` and `stream_interleave.h` when tracing inbound data delivery.

## `sources/bpf-next/include/net/secure_seq.h`
- Purpose: prototypes for secure ephemeral port and initial TCP sequence/timestamp offset generation.
- Important symbols: `union tcp_seq_and_ts_off`, `secure_ipv4_port_ephemeral()`, `secure_ipv6_port_ephemeral()`, `secure_tcp_seq_and_ts_off()`, `secure_tcpv6_seq_and_ts_off()`, and inline convenience wrappers `secure_tcp_seq()` / `secure_tcpv6_seq()`.
- Dependencies/integration: depends on `struct net` and uses `init_net` for the simple wrappers; consumed by TCP/IPv4/IPv6 setup paths.
- Risks: security-sensitive API surface; callers choosing `init_net` wrappers instead of per-net variants would bypass namespace-specific entropy context.
- Study notes: the `seq` and `ts_off` are computed together, suggesting shared hashing/state for SYN sequence hardening and timestamp randomization.

## `sources/bpf-next/include/net/seg6.h`
- Purpose: core SRv6 header for checksum adjustment helpers, per-net SRv6 data, and major SRH processing entry points.
- Important symbols: `update_csum_diff4()`, `update_csum_diff16()`, `struct seg6_pernet_data`, `seg6_pernet()`, init/exit hooks, SRH validation/lookup/encap functions, and `seg6_get_daddr()`.
- Dependencies/integration: depends on IPv6, netns storage, optional `CONFIG_IPV6_SEG6_HMAC`, and optional lwtunnel/local support via config-gated init stubs.
- Risks: checksum helpers mutate skb checksum incrementally and assume correct old/new address input. `seg6_get_daddr()` relies on `inet6_skb_parm` flag/offset correctness.
- Study notes: read this as the shared substrate for multiple SRv6 feature modules; most logic is delegated to out-of-line implementations.

## `sources/bpf-next/include/net/seg6_hmac.h`
- Purpose: SRv6 HMAC support definitions and API.
- Important symbols: `SEG6_HMAC_RING_SIZE`, `struct seg6_hmac_info` with raw and prepared key material, lookup/add/del APIs, `seg6_hmac_compute()`, `seg6_push_hmac()`, `seg6_hmac_validate_skb()`, and per-net init/exit hooks.
- Dependencies/integration: couples crypto SHA1/SHA256 support with SRH processing, per-net hash tables, and routing/socket headers.
- Risks: key material is retained both raw (`secret`) and prepared (`key` union), so secrecy/lifetime discipline matters. Algorithm choice is runtime via `alg_id`.
- Study notes: this header separates storage/indexing concerns (`seg6_hmac_info`) from packet-path helpers. Config stubs show the whole feature can compile out cleanly.

## `sources/bpf-next/include/net/seg6_local.h`
- Purpose: local SRv6 helper declarations, especially for BPF access to SRH state.
- Important symbols: `seg6_lookup_nexthop()`, `seg6_bpf_has_valid_srh()`, `struct seg6_bpf_srh_state`, and `DECLARE_PER_CPU(seg6_bpf_srh_states)`.
- Dependencies/integration: depends on per-CPU storage, IPv6 SRH structs, and local locking (`local_lock_t`); intended for seg6 local actions and eBPF integration.
- Risks: per-CPU cached SRH state with lock protection indicates nontrivial reentrancy/softirq constraints; misuse could leak stale SRH pointers across packet handling.
- Study notes: this is a narrow internal header; the per-CPU state object is the key design clue.

## `sources/bpf-next/include/net/selftests.h`
- Purpose: in-kernel network selftest support API, mainly for ethtool loopback-style tests.
- Important symbols: `struct net_packet_attrs`, `struct net_test_priv`, packed `struct netsfhdr`, packet constants, and config-gated APIs `net_test_get_skb()`, `net_selftest()`, `net_selftest_get_count()`, `net_selftest_get_strings()`.
- Dependencies/integration: works with `ethtool_test`, `net_device`, skb generation, packet handlers, and completion-based result collection.
- Risks: test packet metadata is rich enough to exercise VLANs, queue mapping, checksum faults, and size bounds; production code must tolerate stubs when `CONFIG_NET_SELFTESTS` is off.
- Study notes: good example of kernel feature gating pattern: real implementations under config, benign no-op stubs otherwise.

## `sources/bpf-next/include/net/slhc_vj.h`
- Purpose: Van Jacobson TCP/IP header compression definitions for SLIP/serial links.
- Important symbols: packet type and change-bit macros (`SL_TYPE_*`, `NEW_*`, `SPECIAL_*`), `struct cstate`, `struct slcompress`, and APIs `slhc_init()`, `slhc_compress()`, `slhc_uncompress()`, `slhc_remember()`, `slhc_toss()`.
- Dependencies/integration: depends on IPv4/TCP header layouts and serial-line framing code elsewhere; keeps per-conversation saved header state.
- Risks: ancient, stateful compression protocol with array/ring-managed connection slots; decompressor state loss requires toss/resync behavior. Option buffers are fixed-size arrays.
- Study notes: comments here are effectively the protocol specification and worth reading first; the code model is sender/receiver shared header-state plus delta encoding.

## `sources/bpf-next/include/net/smc.h`
- Purpose: socket-facing definitions for SMC and SMCD/ISM device integration.
- Important symbols: `SMC_MAX_PNETID_LEN`, `struct smc_hashinfo`, `ISM_RESERVED_VLANID`, `struct smcd_gid`, `struct smcd_dev`, `struct smc_hs_ctrl`, and `smc_call_hsbpf` macro.
- Dependencies/integration: ties SMC to device discovery (`dibs_dev`), connection arrays, per-net handshake control (`sock_net(...)->smc.hs_ctrl`), optional BPF-based SYN/SYN-ACK option control, and wait queues/workqueues.
- Risks: handshake control can be inherited and overridden dynamically; macro hides RCU dereference of per-net control state. Device object mixes connection tables, VLANs, link groups, and teardown signaling.
- Study notes: the BPF hook surface is the standout feature here. `smc_hs_ctrl` is a policy plug-in, not transport data plane logic.

## `sources/bpf-next/include/net/snmp.h`
- Purpose: shared kernel SNMP/MIB counter definitions and update macros for networking subsystems.
- Important symbols: `struct snmp_mib`, per-protocol mib structs (`ipstats_mib`, `icmp_mib`, `tcp_mib`, `udp_mib`, `linux_mib`, etc.), declaration macros, and update macros such as `SNMP_INC_STATS`, `SNMP_ADD_STATS64`, `SNMP_UPD_PO_STATS64`.
- Dependencies/integration: depends on per-CPU storage, atomic ops, and `u64_stats_sync`; consumers are network protocol implementations exporting `/proc` stats or related MIBs.
- Risks: 32-bit vs 64-bit handling diverges materially; on 32-bit, 64-bit updates require explicit sync sections and BH disabling. Misusing `__SNMP_*` vs public macros can break preemption/softirq safety.
- Study notes: this header is about counter mechanics more than MIB names. The macro split is important: plain, atomic-long, and 64-bit sync-safe variants are distinct tools.

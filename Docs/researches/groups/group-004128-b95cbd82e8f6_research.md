## `sources/bpf-next/net/rxrpc/sendmsg.c`
- Purpose: AF_RXRPC transmit-side implementation for `sendmsg()`, including client-call creation, control-message parsing, queueing of DATA packets, and kernel-facing helpers for sending, aborting, and setting Tx length.
- Important symbols: `rxrpc_propose_abort()` schedules aborts via lockless `smp_store_release()` on `call->send_abort`; `rxrpc_send_data()` is the main data path; `rxrpc_sendmsg_cmsg()` parses `SOL_RXRPC` cmsgs such as `RXRPC_USER_CALL_ID`, `RXRPC_ABORT`, `RXRPC_TX_LENGTH`, and timeout settings; `rxrpc_do_sendmsg()` is the userspace entry path; `rxrpc_kernel_send_data()`, `rxrpc_kernel_abort_call()`, and `rxrpc_kernel_set_tx_length()` are exported kernel APIs.
- Dependencies/configuration: tightly coupled to `struct rxrpc_call`, `struct rxrpc_conn`, security ops (`alloc_txbuf()`, `secure_packet()`, `rxrpc_init_client_conn_security()`), wait queues, socket timeouts, and internal tracing/statistics hooks from `ar-internal.h`.
- Integration role: bridges userspace `sendmsg()` and in-kernel services onto the same call state machine, enforces send-window backpressure, and hands fully secured `rxrpc_txbuf`s into the per-call transmit queue.
- Risks: locking is subtle because `rxrpc_send_data()` may drop `call->user_mutex` while waiting for Tx window space and then reload state; send validity depends on call state and `tx_total_len` invariants; queue sequencing relies on ordered `send_top` publication; timeout handling is worth checking closely for unit consistency in the hard-timeout path.
- Study notes: follow the path `rxrpc_do_sendmsg()` -> `rxrpc_sendmsg_cmsg()`/call lookup -> `rxrpc_send_data()` -> `rxrpc_queue_packet()` to understand the protocol-facing transmit lifecycle.

## `sources/bpf-next/net/rxrpc/server_key.c`
- Purpose: RxRPC server-side key management, defining the `rxrpc_s` key type and helpers to attach server security keyrings and response-management policy to sockets.
- Important symbols: `key_type_rxrpc_s`; description validator `rxrpc_vet_description_s()` for `"<serviceId>:<securityIndex>[:...]"`; `rxrpc_preparse_s()` dispatches to security-class-specific server-key parsing; `rxrpc_server_keyring()` resolves a userspace-provided keyring description; `rxrpc_sock_set_security_keyring()` and `rxrpc_sock_set_manage_response()` are exported kernel helpers.
- Dependencies/configuration: uses the Linux keyring subsystem (`request_key`, `generic_key_instantiate`), `rxrpc_security_lookup()`, and optional security-class hooks such as `preparse_server_key`, `free_preparse_server_key`, `destroy_server_key`, and `describe_server_key`.
- Integration role: provides the indirection layer between generic RxRPC sockets and concrete security-class key material, including userspace-assisted challenge/response handling via `RXRPC_SOCK_MANAGE_RESPONSE`.
- Risks: description parsing is intentionally strict; security keyring can only be set once; kernel helper additionally requires `RXRPC_UNBOUND` state; behavior differs by security class because some classes may ignore manage-response.
- Study notes: this file is mostly dispatch glue; the real key semantics live behind `struct rxrpc_security` hooks.

## `sources/bpf-next/net/rxrpc/skbuff.c`
- Purpose: tiny accounting/tracing wrapper layer around `sk_buff` lifetime events in RxRPC.
- Important symbols: `rxrpc_new_skb()`, `rxrpc_see_skb()`, `rxrpc_get_skb()`, `rxrpc_free_skb()`, `rxrpc_purge_queue()`, and the `select_skb_count()` macro.
- Dependencies/configuration: depends on global atomic counters such as `rxrpc_n_rx_skbs` and tracepoints like `trace_rxrpc_skb()`.
- Integration role: standardizes how RxRPC tracks skb allocations, references, frees, and queue purges for debugging and telemetry.
- Risks: the counter tracks the RxRPC accounting model, not necessarily a pure object-count; callers need to use these helpers consistently or traces become misleading.
- Study notes: this file is instrumentation support, not packet-processing logic.

## `sources/bpf-next/net/rxrpc/sysctl.c`
- Purpose: registers RxRPC runtime tunables under `net/rxrpc`.
- Important symbols/configuration: `rxrpc_sysctl_table[]` exposes timing knobs (`soft_ack_delay`, `idle_ack_delay`, idle connection expiry), optional injected receive delay under `CONFIG_AF_RXRPC_INJECT_RX_DELAY`, and non-time limits like `reap_client_conns`, `max_backlog`, `rx_window_size`, `rx_mtu`, and `rx_jumbo_max`.
- Dependencies: kernel sysctl handlers such as `proc_doulongvec_minmax`, `proc_doulongvec_ms_jiffies_minmax`, and `proc_dointvec_minmax`; RxRPC globals declared elsewhere.
- Integration role: provides operator-facing control of protocol timing and queue/window sizing without rebuilding the kernel.
- Risks: handlers mix raw millisecond values and ms-to-jiffies conversions, so the comments matter; registration is against `init_net`, so this is not defining per-netns tables here.
- Study notes: read the chosen proc handler before assuming units or storage format for any given variable.

## `sources/bpf-next/net/rxrpc/txbuf.c`
- Purpose: allocation, tracing, and refcounted lifetime management for RxRPC transmit buffers.
- Important symbols: `rxrpc_alloc_data_txbuf()` allocates `struct rxrpc_txbuf` plus payload storage from the connection’s page-frag allocator; `rxrpc_see_txbuf()` traces; `rxrpc_put_txbuf()` decrements refcount and frees; global counters `rxrpc_txbuf_debug_ids` and `rxrpc_nr_txbuf`.
- Dependencies/configuration: uses `page_frag_alloc_align()` under `call->conn->tx_data_alloc_lock`, buffer layout knowledge (`struct rxrpc_jumbo_header`), and per-call sequencing via `call->send_top + 1`.
- Integration role: this is the storage unit later filled, secured, queued, retransmitted, and freed by the send path.
- Risks: allocation and free behavior rely on the page-frag API and stored interior pointer semantics; sequence assignment assumes caller serialization; buffer layout deliberately omits a full wire header to avoid zerocopy corruption issues.
- Study notes: understand `doff` and `txb->data` placement before reading security-layer code that writes headers/trailers.

## `sources/bpf-next/net/rxrpc/utils.c`
- Purpose: utility for extracting an RxRPC peer address from an incoming skb.
- Important symbols: `rxrpc_extract_addr_from_skb()`.
- Dependencies/configuration: interprets `skb->protocol`, `udp_hdr()`, `ip_hdr()`, and optionally `ipv6_hdr()` under `CONFIG_AF_RXRPC_IPV6`.
- Integration role: converts packet metadata into `struct sockaddr_rxrpc`, likely for peer lookup, tracing, or call association elsewhere.
- Risks: only handles IPv4 and optional IPv6 UDP transport; unknown Ethernet protocol logs a rate-limited warning and returns `-EAFNOSUPPORT`.
- Study notes: this is transport-address extraction only; it does not parse RxRPC headers.

## `sources/bpf-next/net/sched/Kconfig`
- Purpose: top-level traffic-control configuration surface for schedulers, classifiers, ematches, and actions under `NET_SCHED`.
- Important symbols/configuration: `NET_SCHED` root; scheduler toggles like `NET_SCH_*`; classifier/action toggles `NET_CLS`, `NET_EMATCH`, `NET_CLS_ACT`; visible newer surfaces include `NET_SCH_BPF`, `NET_ACT_CT`, `NET_ACT_GATE`, `NET_TC_SKB_EXT`; `NET_SCH_DEFAULT` selects default qdisc via `DEFAULT_NET_SCH`.
- Dependencies: many options select lower-level capabilities (`NET_XGRESS`, `SKB_EXTENSIONS`, `NF_CONNTRACK_*`, `BPF_SYSCALL`, `DEBUG_INFO_BTF`, etc.) and directly drive object selection in `net/sched/Makefile`.
- Integration role: this file defines which tc subsystems are compiled, modularized, and exposed to userspace.
- Risks: dependency combinatorics are significant; some features are conditionally visible only with specific networking, BPF, or netfilter stacks; module names in help text must match Makefile outputs.
- Study notes: use this file to map feature names to `CONFIG_` symbols before reading any `act_*.c` or `sch_*.c` implementation.

## `sources/bpf-next/net/sched/Makefile`
- Purpose: build manifest for `net/sched`, mapping `CONFIG_*` symbols to core tc objects, qdiscs, classifiers, ematches, and actions.
- Important symbols/configuration: unconditional core objects `sch_generic.o` and `sch_mq.o`; conditional inclusion of `sch_api.o`, `act_api.o`, classifier modules, and action modules such as `act_bpf.o`, `act_ct.o`, `act_gate.o`, `act_ctinfo.o`.
- Dependencies: driven directly by Kconfig symbols defined in `net/sched/Kconfig` and adjacent subsystem Kconfigs.
- Integration role: shows which object file implements which feature and whether it is built into the kernel or as a module.
- Risks: Kconfig/Makefile drift would surface as missing features or dead config options; module names in help text should align with these filenames.
- Study notes: for this subset, this file is the quickest map from `CONFIG_NET_ACT_*` or `CONFIG_NET_SCH_*` to source file.

## `sources/bpf-next/net/sched/act_api.c`
- Purpose: central traffic-control action framework covering action registration, IDR-backed object lifetime, netlink create/get/delete, execution, and hardware offload plumbing.
- Important symbols: `tcf_action_exec()` runs an action array and handles `PIPE`, `REPEAT`, `JUMP`, and `GOTO_CHAIN`; `tcf_register_action()`/`tcf_unregister_action()` manage action types; `tcf_idr_*` functions own action object allocation/refcounting; `tcf_action_init()` builds arrays from netlink; `tc_ctl_action()` and `tc_dump_action()` are RTNL entry points; `tcf_action_offload_*()` bridges to flow offload.
- Dependencies/configuration: relies on `struct tc_action_ops` implementations supplied by individual actions, IDR/mutex/RCU/module lifetime machinery, rtnetlink, and optional fragment-xmit hook via `tcf_frag_xmit_count`.
- Integration role: every standalone tc action module plugs into this file’s registration, object storage, dumping, and destroy/offload flow.
- Risks: lifetime rules are intricate because references, bind counts, module refs, IDR placeholders, and RCU cleanup all interact; netlink module autoload returns `-EAGAIN` intentionally after `request_module()`; `SKIP_HW`/`SKIP_SW` flag validation and action/filter compatibility checks are easy to misread.
- Study notes: follow `tcf_action_init()` for create paths and `tcf_action_exec()` for datapath behavior; those two functions explain most of the framework contract.

## `sources/bpf-next/net/sched/act_bpf.c`
- Purpose: tc action that executes either classic BPF bytecode or an eBPF program of type `BPF_PROG_TYPE_SCHED_ACT`.
- Important symbols: `struct tcf_bpf_cfg`; `tcf_bpf_act()` runs the program and maps return values to tc opcodes; `tcf_bpf_init_from_ops()` builds a cBPF program from inline ops; `tcf_bpf_init_from_efd()` acquires an eBPF program by FD; `tcf_bpf_dump()` reports either bytecode or eBPF ID/tag/name.
- Dependencies/configuration: BPF core APIs (`bpf_prog_create`, `bpf_prog_get_type`, `bpf_prog_run_data_pointers`), tc action framework, per-net registration via `tcf_register_action()`.
- Integration role: lets tc attach programmable packet logic as an action stage, with replace semantics and RCU-safe program swapping.
- Risks: exactly one of inline ops or eBPF FD must be supplied; ingress execution temporarily pushes MAC header before running the program; unknown BPF return values collapse to `TC_ACT_UNSPEC`; replacement waits for `synchronize_rcu()` before freeing old program state.
- Study notes: the execution contract is “BPF may override the configured default action,” not “BPF always fully decides the action.”

## `sources/bpf-next/net/sched/act_connmark.c`
- Purpose: tc action that copies a conntrack mark into `skb->mark`.
- Important symbols: `tcf_connmark_act()`; params struct `tcf_connmark_parms` with `net`, `zone`, and `action`; `tcf_connmark_init()`/`tcf_connmark_dump()`/`tcf_connmark_cleanup()`.
- Dependencies/configuration: netfilter conntrack tuple lookup (`nf_ct_get`, `nf_ct_get_tuplepr`, `nf_conntrack_find_get`, zones), tc action framework, IPv4/IPv6 header availability.
- Integration role: allows tc rules to restore or reuse conntrack marking during packet classification/action processing.
- Risks: only meaningful for IPv4/IPv6 packets; ingress may require explicit lookup if skb has no cached conntrack; this action uses “overlimits” stats as a count of successful mark copies, which is non-obvious.
- Study notes: compare with `act_ctinfo.c`; `connmark` copies the whole mark, whereas `ctinfo` can selectively map mark bits into DSCP or skb mark.

## `sources/bpf-next/net/sched/act_csum.c`
- Purpose: recomputes checksums after packet mangling, across IPv4/IPv6 and several upper-layer protocols.
- Important symbols: protocol helpers such as `tcf_csum_ipv4_tcp()`, `tcf_csum_ipv6_udp()`, `tcf_csum_sctp()`; top-level `tcf_csum_act()` handles VLAN-unwrapping and dispatch; `tcf_csum_offload_act_setup()` maps to `FLOW_ACTION_CSUM`.
- Dependencies/configuration: protocol helpers from IP/TCP/UDP/ICMP/SCTP stacks, skb writability helpers, tc action framework, offload flow-action support.
- Integration role: commonly paired with packet-editing actions so software or hardware pipelines can restore checksum correctness.
- Risks: packet pulls/writability failures drop the packet; some odd packets are intentionally ignored rather than rejected (`ignore_obscure_skb`); GSO packets often bypass recalculation; nested VLAN handling temporarily mutates skb data pointers and then restores them.
- Study notes: the `update_flags` bitmask is the feature selector; understanding that mask is key to understanding why a checksum was or was not touched.

## `sources/bpf-next/net/sched/act_ct.c`
- Purpose: full tc connection-tracking action, including zone selection, NAT, helper assignment, mark/label updates, commit/clear semantics, and hardware-offload flow-table integration.
- Important symbols: `tcf_ct_act()` is the main datapath; `struct tcf_ct_params` is populated by `tcf_ct_fill_params()` and NAT helper `tcf_ct_fill_params_nat()`; per-zone offload tables are managed through `struct tcf_ct_flow_table`, `zones_ht`, and `act_ct_wq`; offload callbacks are implemented by `tcf_ct_offload_act_setup()`.
- Dependencies/configuration: deep netfilter stack (`nf_conntrack`, NAT, helpers, labels, seqadj, flow table, defrag), tc action core, ingress/clsact attachment requirements, and static branch `tcf_frag_xmit_count`.
- Integration role: this is the bridge between tc classification/action pipelines and conntrack state, both in software and in hardware offload-capable flow tables.
- Risks: behavior is highly stateful; fragment handling, cached `skb->_nfct`, helper assignment, NAT commit, and flow-table promotion all interact; offload support is protocol- and state-dependent; binding is explicitly rejected outside ingress/clsact.
- Study notes: there are effectively two engines here: the immediate tc packet path and the per-zone `nf_flowtable` acceleration path. Read both to understand observed behavior.

## `sources/bpf-next/net/sched/act_ctinfo.c`
- Purpose: extracts selected conntrack mark bits into packet DSCP and/or copies conntrack mark bits into `skb->mark`.
- Important symbols: `tcf_ctinfo_act()`; helpers `tcf_ctinfo_dscp_set()` and `tcf_ctinfo_cpmark_set()`; validation in `tcf_ctinfo_init()` enforces DSCP-mask shape and state-mask non-overlap.
- Dependencies/configuration: conntrack lookup APIs, IPv4/IPv6 DSCP helpers, tc action framework, per-action atomic64 counters for DSCP/cpmark statistics.
- Integration role: lets tc restore QoS or mark state from conntrack metadata without running the heavier `ct` action.
- Risks: DSCP mode requires a contiguous 6-bit mask; writable-header failures are counted separately; fallback conntrack lookup is needed when skb has no cached ct state; semantics depend on configured mode bits.
- Study notes: this action is a targeted metadata transformer, not a general conntrack operator.

## `sources/bpf-next/net/sched/act_gact.c`
- Purpose: generic action primitive implementing simple tc verbs such as accept, drop, trap, goto-chain, and optional probabilistic fallback behavior.
- Important symbols: `tcf_gact_act()`; optional probability helpers `gact_net_rand()` and `gact_determ()` under `CONFIG_GACT_PROB`; `tcf_gact_init()` validates and installs control action and probability settings; `tcf_gact_offload_act_setup()` maps supported cases to `FLOW_ACTION_*`.
- Dependencies/configuration: tc action core, optional `CONFIG_GACT_PROB`, flow offload integration.
- Integration role: base action used widely when a rule just needs a control opcode rather than protocol-aware processing.
- Risks: fallback probability config cannot use `goto chain`; some tc verbs (`continue`, `reclassify`, `pipe`) are intentionally not offloadable; probability fields rely on memory-ordering comments between init and fast path.
- Study notes: for many deployments this is the simplest “policy decision” action, so understanding its opcode mapping helps interpret tc filter graphs.

## `sources/bpf-next/net/sched/act_gate.c`
- Purpose: time-aware gate action implementing scheduled open/close windows with optional per-entry octet budgets.
- Important symbols: timer helpers `gate_get_start_time()`, `gate_start_timer()`, `gate_timer_func()`; `tcf_gate_act()` enforces current gate state and max-octet budget; config parsing is built around `struct tcf_gate_params` and nested entry parsing (`parse_gate_list()` / `parse_gate_entry()`); offload export uses `tcf_gate_offload_act_setup()`.
- Dependencies/configuration: hrtimers, clock-id to `tk_offsets` resolution, tc action core, `FLOW_ACTION_GATE` offload representation.
- Integration role: provides TSN-style gating behavior in tc, with schedule entries stored as a list and a timer advancing between them.
- Risks: timer/base-time/clock changes require careful cancellation and restart; create is invalid with an empty entry list; packets can be dropped either because the gate is closed or because the current entry exceeded its octet budget; state is lock-protected and time-sensitive.
- Study notes: the runtime state (`current_gate_status`, `current_close_time`, `next_entry`) matters as much as the configured schedule.

## `sources/bpf-next/net/sched/act_ife.c`
- Purpose: Inter-FE action that encodes metadata into packets or decodes metadata from packets, plus a registry for pluggable metadata operators.
- Important symbols: exported metadata helpers such as `ife_encode_meta_u16/u32()`, `ife_get_meta_u16/u32()`, `ife_alloc_meta_u16/u32()`; registry functions `register_ife_op()` / `unregister_ife_op()` and lookup `find_ife_oplist()`; action paths `tcf_ife_encode()`, `tcf_ife_decode()`, and `tcf_ife_init()`.
- Dependencies/configuration: `net/ife.h`, metadata operator modules, tc action core, Ethernet header manipulation, optional module autoload for metadata decoders/encoders.
- Integration role: acts as a metadata transport mechanism inside tc pipelines, with per-action lists of metadata items or “use all known metadata” fallback.
- Risks: encode path is MTU-sensitive and drops on malformed/failed encode; decode path treats unknown metadata IDs as overlimit-style events rather than hard failure; metadata operator lifetime depends on module refs and RCU cleanup; the `EXPORT_SYMBOL_GPL()` lines around register/unregister deserve a careful read because their pairing is visually surprising.
- Study notes: this file is both a framework and an action. Separate “metadata-op registry mechanics” from “packet encode/decode path” when studying it.

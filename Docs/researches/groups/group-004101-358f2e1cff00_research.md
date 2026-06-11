## `sources/bpf-next/net/mptcp/pm_netlink.c`

- Purpose: generic netlink front-end for the MPTCP path manager. It parses netlink address payloads, serves PM commands like get/dump/set-flags, and emits multicast PM event notifications to userspace.
- Important symbols/configuration: `mptcp_genl_family`, `mptcp_pm_mcgrps`, `MPTCP_PM_CMD_GRP_OFFSET`, `MPTCP_PM_EV_GRP_OFFSET`, and `CONFIG_MPTCP_IPV6`-guarded IPv6 address handling. `mptcp_pm_parse_pm_addr_attr()` is the central nested-attribute parser; `mptcp_nl_fill_addr()` is the serializer.
- Dependencies: generated PM netlink definitions from `mptcp_pm_gen.h`, generic netlink helpers, and both PM backends via `mptcp_pm_nl_*` and `mptcp_userspace_pm_*`. The presence of `MPTCP_PM_ATTR_TOKEN` selects userspace-PM socket-specific behavior instead of namespace-global kernel PM behavior.
- Integration role: command handlers such as `mptcp_pm_nl_get_addr_doit()` and dump/set-flags entry points are wired into the generic netlink family; event helpers (`mptcp_event_*`) publish MPTCP lifecycle, address, subflow, and listener state to the PM event multicast group.
- Risks: payload shape varies by family and event type, so attribute omissions are fatal; event allocation uses both `GFP_KERNEL` and `GFP_ATOMIC` depending call context; `require_family=false` allows partial address keys for lookups, so callers must know which fields are meaningful.
- Study notes: follow this with `mptcp_pm_gen.h` for policy/op tables and with `pm_userspace.c` / kernel PM code to see what each command actually manipulates.

## `sources/bpf-next/net/mptcp/pm_userspace.c`

- Purpose: per-connection userspace path-manager state and netlink command implementation. It owns the MPTCP-socket-local address list used when userspace drives ADD_ADDR, subflow creation/destruction, priority changes, and address removal.
- Important symbols/configuration: `mptcp_for_each_userspace_pm_addr`, `mptcp_userspace_pm_append_new_local_addr()`, `mptcp_userspace_pm_delete_local_addr()`, `mptcp_userspace_pm_get_sock()`, and netlink handlers `mptcp_pm_nl_announce_doit()`, `mptcp_pm_nl_remove_doit()`, `mptcp_pm_nl_subflow_create_doit()`, `mptcp_pm_nl_subflow_destroy_doit()`.
- Dependencies: `protocol.h` PM helpers, token lookup via `mptcp_token_get_sock()`, PM core helpers such as `mptcp_pm_alloc_anno_list()`, `mptcp_pm_announce_addr()`, `mptcp_pm_remove_addr()`, `mptcp_pm_mp_prio_send_ack()`, and transport actions like `__mptcp_subflow_connect()` / `mptcp_close_ssk()`.
- Integration role: this is the userspace-controlled PM backend selected when `msk->pm.pm_type == MPTCP_PM_TYPE_USERSPACE`. `pm_netlink.c` dispatches here whenever a token-scoped PM command arrives.
- Risks: address entries are deduplicated by address and/or ID under subtle rules; `mptcp_userspace_pm_delete_local_addr()` has an explicit TODO about missing refcounting for reused entries; remove-by-ID manually adjusts `sk_omem_alloc` after `kfree_rcu_mightsleep()`, so memory accounting is delicate.
- Study notes: watch how `pm.lock` and the main socket lock are combined. The code generally validates token, PM mode, address family, flags, and ports before touching subflow state.

## `sources/bpf-next/net/mptcp/protocol.c`

- Purpose: core MPTCP protocol implementation. It defines the MPTCP socket `proto`, send/receive paths, retransmission and close state machines, fallback behavior, accept/listen/connect glue, workqueue processing, and per-CPU delegated subflow actions.
- Important symbols/configuration: `mptcp_prot`, `mptcp_stream_ops`, `mptcp_protosw`, IPv6 variants, `mptcp_worker`, `mptcp_retransmit_timer`, `mptcp_tout_timer`, `mptcp_sendmsg()`, `mptcp_recvmsg()`, `mptcp_data_ready()`, `mptcp_finish_join()`, `mptcp_close_ssk()`, and `__mptcp_try_fallback()`. `CONFIG_MPTCP_IPV6` gates major protocol branches.
- Dependencies: heavy TCP/inet core APIs, subflow code, PM hooks, scheduler hooks, token management, tracepoints, MIB stats, memcg/RFS/NAPI infrastructure, and helpers declared in `protocol.h`.
- Integration role: this file is the runtime hub. Subflows deliver TCP data into MPTCP queues here; the scheduler chooses subflows for transmit/retransmit here; PM code is notified of new connections/subflows/close here; socket syscalls land here through `proto_ops`.
- Risks: lock ordering is complex (`sk_lock`, MPTCP data lock, subflow socket locks, `fallback_lock`, BH/NAPI contexts); fallback and close paths special-case the first subflow lifetime; send-side fragmentation/retransmission and receive-side OFO coalescing are tightly coupled to sequence/accounting invariants.
- Study notes: a useful mental model is “MPTCP socket owns logical data sequence space and policy; subflow sockets own per-path TCP transport.” Read alongside `protocol.h` first, then trace one happy-path send, one receive, and one close/fallback path.

## `sources/bpf-next/net/mptcp/protocol.h`

- Purpose: shared internal contract for the MPTCP implementation. It defines protocol constants, main state structures, inline helpers, lock/context expectations, and cross-file function prototypes.
- Important symbols/configuration: option/subtype/length macros, DSS/PRIO/RST flags, work/callback flag enums, `struct mptcp_sock`, `struct mptcp_subflow_context`, `struct mptcp_pm_data`, `struct mptcp_data_frag`, `struct mptcp_options_received`, and helper macros like `mptcp_for_each_subflow`.
- Dependencies: Linux TCP/inet/genetlink headers plus UAPI `linux/mptcp.h` and reset-reason definitions. Many exported prototypes bind together protocol, scheduler, token, PM, sockopt, subflow, and diag code.
- Integration role: almost every other file in this subset depends on these layouts and inlines. Helpers here encode core invariants: sequence comparison, queue access, fallback checks, receive-window math, delegated-action scheduling, timeout helpers, sndbuf propagation, and PM mode tests.
- Risks: several struct members are grouped into `reset` regions and zeroed wholesale, so extending them requires preserving reset semantics; many helpers assume specific caller context and lock ownership only documented in comments; debug builds redefine `tcp_sk()`/`mptcp_sk()` to catch wrong-socket misuse.
- Study notes: this file is the map for the subsystem. Read the comments around `mptcp_sock`, `mptcp_subflow_context`, `mptcp_try_fallback()`, delegated actions, and PM helpers before diving deeper into implementation files.

## `sources/bpf-next/net/mptcp/sched.c`

- Purpose: scheduler registry and default scheduler implementation for choosing which subflow should send new data or retransmissions.
- Important symbols/configuration: global RCU list `mptcp_sched_list`, lock `mptcp_sched_list_lock`, default ops `mptcp_sched_default`, registration helpers `mptcp_register_scheduler()` / `mptcp_unregister_scheduler()`, and per-socket hooks `mptcp_init_sched()`, `mptcp_release_sched()`, `mptcp_sched_get_send()`, `mptcp_sched_get_retrans()`.
- Dependencies: `protocol.h` scheduler interfaces, subflow selection helpers `mptcp_subflow_get_send()` / `mptcp_subflow_get_retrans()`, and module refcount helpers `bpf_try_module_get()` / `bpf_module_put()`.
- Integration role: `protocol.c` asks this layer to mark one or more subflows as `scheduled`; the default scheduler is intentionally thin and delegates real path choice to the transport heuristics in `protocol.c`.
- Risks: fallback mode bypasses custom scheduling and uses the first subflow only; callers short-circuit if any subflow already has `scheduled=true`, so custom schedulers must set and clear that bit consistently; unregister never removes the built-in default.
- Study notes: most “policy” is not here. The interesting send-path heuristics live in `mptcp_subflow_get_send()` and retransmission selection in `mptcp_subflow_get_retrans()` inside `protocol.c`.

## `sources/bpf-next/net/mptcp/sockopt.c`

- Purpose: MPTCP-aware `setsockopt`/`getsockopt` layer. It decides which options apply only to the logical MPTCP socket, which must be mirrored to all subflows, which only affect the first subflow, and which are unsupported.
- Important symbols/configuration: `__mptcp_tcp_fallback()`, `sockopt_seq_reset()`, `sockopt_seq_inc()`, `mptcp_sockopt_sync_locked()`, `mptcp_supported_sockopt()`, and MPTCP diagnostics getters such as `mptcp_getsockopt_info()`, `mptcp_getsockopt_full_info()`, `mptcp_getsockopt_tcpinfo()`, `mptcp_getsockopt_subflow_addrs()`.
- Dependencies: TCP/IP socket option helpers, usercopy helpers, MPTCP diag structures from `<net/mptcp.h>`, and subflow iteration/sync hooks from `protocol.h`.
- Integration role: user-visible socket configuration flows through here. New subflows inherit accumulated socket settings via `mptcp_sockopt_sync_locked()` and the `setsockopt_seq` generation check, which is consumed during join/setup paths elsewhere.
- Risks: semantics intentionally differ between pre-connect first-subflow options, connected multi-subflow options, and fallback-to-TCP pass-through; several options are rejected because naive replication across subflows would break TCP or MPTCP invariants; sync correctness depends on every mutating path bumping `setsockopt_seq`.
- Study notes: the clearest pattern is to group options by propagation strategy: MPTCP-only state, first-subflow-only state, all-subflow replicated state, and unsupported state. The diagnostic getters are also the main ABI surface for userspace observability.

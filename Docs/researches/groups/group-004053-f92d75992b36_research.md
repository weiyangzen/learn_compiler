## `sources/bpf-next/net/core/sock.c`
- Purpose: central socket-core implementation for generic `struct sock` lifecycle, buffering, locking, socket options, protocol registration, and memory accounting.
- Important symbols: capability helpers `sk_ns_capable`/`sk_capable`/`sk_net_capable`; queue/receive path `__sock_queue_rcv_skb`, `__sk_receive_skb`; timeout helpers `sock_get_timeout`, `sock_copy_user_timeval`, `sock_set_timeout`; socket options `sk_setsockopt`/`sk_getsockopt`; lifecycle `sk_alloc`, `sk_clone`, `sk_free`, `sk_destruct`, `sock_init_data_uid`; memory helpers `__sk_mem_schedule`, `__sk_mem_reclaim`, `sock_kmalloc`; protocol registry `proto_register`/`proto_unregister`.
- Configuration/state: global tunables `sysctl_wmem_max`, `sysctl_rmem_max`, `sysctl_wmem_default`, `sysctl_rmem_default`; static keys `memalloc_socks_key`, `net_high_order_alloc_disable_key`; per-AF lock-class keys and names for lockdep; optional blocks under `CONFIG_PAGE_POOL`, `CONFIG_PROC_FS`, `CONFIG_NET_RX_BUSY_POLL`, `CONFIG_CGROUP_BPF`, `CONFIG_MEMCG`.
- Dependencies: heavily callback-driven through `struct proto` and `struct proto_ops`; integrates with memcg/proto-memory, cgroup BPF sock ops/storage, reuseport, sock_diag, XFRM, filters/BPF attach APIs, net namespaces, procfs, busy-poll, and device binding.
- Integration role: this is the shared substrate that AF/protocol implementations rely on for common semantics; protocols plug in via `sk->sk_prot` and family ops, while higher-level sysctls and diagnostics observe the state maintained here.
- Risks: extremely concurrency-sensitive code around `sk_refcnt`, `sk_wmem_alloc`, RCU frees, backlog handling, lock ordering (`sk_lock`, callback locks, queue locks), and raw `sock_copy()` field-copy boundaries; option handling mixes capability checks, compat time layouts, and protocol-specific callbacks, so regressions can break ABI or privilege boundaries.
- Study notes: follow the lifecycle in order: `sk_alloc` -> `sock_init_data_uid` -> option/config changes -> RX/TX accounting (`sock_wfree`/`sock_rfree`) -> `sk_common_release`/`sk_free`; also track which paths require socket lock versus BH lock versus RCU.

## `sources/bpf-next/net/core/sock_destructor.h`
- Purpose: tiny helper header to classify whether an `skb` destructor represents socket write-memory accounting.
- Important symbols: `is_skb_wmem()` returns true for `sock_wfree`, `__sock_wfree`, and `tcp_wfree` when `CONFIG_INET` is enabled.
- Dependencies: depends on `net/tcp.h` for `tcp_wfree` and on destructor symbols defined in socket/TCP core.
- Integration role: gives other core code a single predicate for “TX-owned skb memory” without duplicating destructor comparisons.
- Risks: function-pointer classification is simple but brittle if new TX destructors are introduced and this helper is not updated.
- Study notes: read alongside `sock_wfree`/`__sock_wfree` in `sock.c` to understand what “wmem skb” means operationally.

## `sources/bpf-next/net/core/sock_diag.c`
- Purpose: generic socket-diagnostics netlink core for handler registration, cookie generation, filter/memory reporting, destroy commands, and async destroy-event broadcast.
- Important symbols: `__sock_gen_cookie`, `sock_diag_check_cookie`, `sock_diag_save_cookie`, `sock_diag_put_meminfo`, `sock_diag_put_filterinfo`, handler registry `sock_diag_register`/`sock_diag_unregister`, command dispatch `__sock_diag_cmd`, destroy path `sock_diag_destroy`, deferred notifier `sock_diag_broadcast_destroy`.
- Configuration/state: per-family handler table `sock_diag_handlers[AF_MAX]`, optional inet compatibility hook `inet_rcv_compat`, per-net `diag_nlsk`, global `broadcast_wq`; initialized via `device_initcall(sock_diag_init)`.
- Dependencies: netlink, module refcounting, `sock_load_diag_module()`, family-specific `sock_diag_handler` implementations, per-net registration, generic socket cookie/meminfo helpers from `sock.c`.
- Integration role: bridges socket internals to userspace diagnostic tooling; also coordinates destroy-event fanout for listeners interested in socket teardown.
- Risks: async destroy broadcasting deliberately delays final `sk_destruct`; correctness depends on handler module lifetime, RCU visibility, and successful workqueue/netlink allocation.
- Study notes: separate the two user-visible planes: request/response netlink commands and out-of-band destroy multicasts.

## `sources/bpf-next/net/core/sock_map.c`
- Purpose: implements BPF `SOCKMAP` and `SOCKHASH` map types, program attachment, socket linking/unlinking, redirect helpers, and iterator support.
- Important symbols: map containers `struct bpf_stab` and `struct bpf_shtab`; alloc/free ops `sock_map_alloc`/`sock_hash_alloc`, `sock_map_free`/`sock_hash_free`; update/delete paths `sock_map_update_common`, `sock_hash_update_common`; redirect helpers `bpf_sk_redirect_map`, `bpf_msg_redirect_map`, `bpf_sk_redirect_hash`, `bpf_msg_redirect_hash`; lifecycle overrides `sock_map_unhash`, `sock_map_destroy`, `sock_map_close`; prog/link management `sock_map_prog_update`, `sock_map_link_create`, `sock_map_bpf_prog_query`.
- Configuration/state: allowed create flags are limited by `SOCK_CREATE_FLAG_MASK`; one global `sockmap_mutex` serializes prog/link attach-detach and link access; feature split between array-backed sockmap and hash-bucket sockhash.
- Dependencies: BPF map/prog/link infrastructure, `sk_psock` and parser/verdict machinery, socket locking/RCU, `sock_diag` cookie generation, iter framework, and protocol hook `psock_update_sk_prot`.
- Integration role: this file rewires socket callbacks/protocol ops so BPF can intercept stream/message traffic and redirect between sockets stored in maps.
- Risks: high complexity around mixed locking (`sockmap_mutex`, socket lock, bucket spinlocks, RCU), psock lifetime, and link removal during close/unhash; program compatibility rules are subtle (`stream_verdict` vs `skb_verdict` exclusivity, state checks, supported socket families/types).
- Study notes: study in layers: map storage mechanics, psock/prog linking, redirect helpers, then close/unhash cleanup. The cleanup paths are the most correctness-critical.

## `sources/bpf-next/net/core/sock_reuseport.c`
- Purpose: manages `SO_REUSEPORT` socket groups, optional BPF selection/migration programs, and socket selection for incoming traffic or migrated children.
- Important symbols: group allocator `reuseport_alloc`, join/leave `reuseport_add_sock`, `reuseport_detach_sock`, `reuseport_stop_listen_sock`; selection `reuseport_select_sock`, `reuseport_migrate_sock`; program management `reuseport_attach_prog`, `reuseport_detach_prog`; CPU affinity tracking `reuseport_update_incoming_cpu`.
- Configuration/state: global `reuseport_lock`; ID allocation via `reuseport_ida`; `INIT_SOCKS` initial group capacity; group state keeps active sockets, closed sockets, attached BPF prog, `bind_inany`, `has_conns`, and `incoming_cpu`.
- Dependencies: IP/TCP socket states, BPF reuseport programs, RCU for group pointer publication, `bpf_sk_reuseport_detach`, and socket fields like `sk_incoming_cpu`, `sk_reuseport_cb`, `sk_hash`.
- Integration role: sits on the listener lookup path to choose a member socket after a port match, and supports TCP request migration when listeners are shutting down.
- Risks: correctness depends on carefully partitioning active vs closed sockets, resizing groups without breaking readers, and honoring migration capability rules; selection falls back to hash if BPF is absent or invalid, so bugs can silently shift load-balancing behavior.
- Study notes: understand the two selection modes separately: ordinary packet selection and migration of children from a closing listener. The “closed socket” partition is the unusual part.

## `sources/bpf-next/net/core/stream.c`
- Purpose: generic helpers for stream-style sockets, mainly waiting/wakeup behavior for connect, close, and memory pressure.
- Important symbols: `sk_stream_write_space`, `sk_stream_wait_connect`, `sk_stream_wait_close`, `sk_stream_wait_memory`, `sk_stream_error`, `sk_stream_kill_queues`.
- Dependencies: generic socket waitqueues and flags from `net/sock.h`, TCP state constants, signal handling, and socket error/shutdown state.
- Integration role: shared by TCP-like protocols to avoid duplicating standard stream send/receive blocking semantics.
- Risks: timeout and wakeup logic is subtle; `SOCK_NOSPACE` and `SOCKWQ_ASYNC_NOSPACE` bits must be set/cleared consistently or poll/write wakeups can be lost.
- Study notes: compare `sk_stream_wait_memory()` with `sock_wait_for_wmem()` in `sock.c`; both wait for send-buffer relief but target different protocol assumptions.

## `sources/bpf-next/net/core/sysctl_net_core.c`
- Purpose: defines `/proc/sys/net/core/*` sysctls for global core networking knobs and per-netns core settings.
- Important symbols: handlers `rps_default_mask_sysctl`, `rps_sock_flow_sysctl`, `flow_limit_cpu_sysctl`, `set_default_qdisc`, `proc_do_dev_weight`, `proc_do_rss_key`, `proc_do_skb_defer_max`; tables `net_core_table` and `netns_core_table`; per-net init `sysctl_core_net_init`; init entry `fs_initcall(sysctl_core_init)`.
- Configuration/state: exposes tuning for buffer sizes, backlog/budget, busy-poll, BPF JIT knobs, flow-limit/RPS/RFS, qdisc default, timestamp prequeue, GRO batching, high-order alloc disable, namespace inheritance, and more. Several entries are conditionally compiled by `CONFIG_RPS`, `CONFIG_NET_FLOW_LIMIT`, `CONFIG_NET_SCHED`, `CONFIG_NET_RX_BUSY_POLL`, `CONFIG_BPF_JIT`.
- Dependencies: proc/sysctl framework, per-net registration, `net_hotdata`, RPS/RFS/flow-limit internals, qdisc layer, static keys, and BPF JIT globals.
- Integration role: operational control plane for many behaviors implemented elsewhere in `net/core`, including defaults consumed by `sock.c`.
- Risks: many writes mutate live global/static-key state; namespace handling is intentionally asymmetric, with some values writable only in `init_net` and cloned read-only elsewhere.
- Study notes: separate truly global knobs (`net_core_table`) from per-netns table cloning logic (`netns_core_table` plus `sysctl_core_net_init`).

## `sources/bpf-next/net/core/timestamping.c`
- Purpose: PHY-level PTP timestamp support helpers for cloning TX packets for hardware timestamping and deferring RX timestamp processing.
- Important symbols: `classify`, `skb_clone_tx_timestamp`, `skb_defer_rx_timestamp`.
- Dependencies: PHY/hwtstamp provider model (`hwprov`, `phydev`, `mii_timestamper`), PTP packet classification via `ptp_classify_raw`, skb cloning with socket ownership, and Ethernet headroom assumptions.
- Integration role: adapts generic skb traffic to PHY-backed timestamp engines when the device/provider advertises PHYLIB timestamping.
- Risks: behavior depends on provider source matching `HWTSTAMP_SOURCE_PHYLIB`; RX path temporarily pushes/pulls `ETH_HLEN`, so malformed headroom can skip timestamping.
- Study notes: the TX path clones and hands ownership to PHY timestamp logic; the RX path may return `true` to indicate deferred completion by PHY code.

## `sources/bpf-next/net/core/tso.c`
- Purpose: helper library for building TSO/GSO segment headers, iterating segment payload data, and DMA-mapping payload regions for offload drivers.
- Important symbols: header/data walkers `tso_build_hdr`, `tso_build_data`, `tso_start`; DMA helpers `tso_dma_map_init`, `tso_dma_map_cleanup`, `tso_dma_map_count`, `tso_dma_map_next`; internal `tso_dma_iova_try`.
- Dependencies: skb layout helpers, TCP/UDP/IP header knowledge, VLAN protocol detection, DMA mapping API including IOVA fast path and per-region fallback.
- Integration role: offload-capable drivers can use this shared code to segment headers consistently and walk payload DMA ranges without duplicating skb-frag logic.
- Risks: DMA setup has two modes with different cleanup rules; callers must honor the iterator semantics and avoid per-region unmaps on the IOVA path. Header construction mutates IP ID / payload lengths / TCP sequence state in `struct tso_t`.
- Study notes: start with `tso_start()` to understand iterator initialization, then pair `tso_build_hdr` + `tso_build_data`, then layer in DMA mapping.

## `sources/bpf-next/net/core/utils.c`
- Purpose: miscellaneous network-core utilities for ratelimiting, IPv4/IPv6 text parsing, sockaddr construction with scope handling, wildcard-address checks, and checksum adjustment helpers.
- Important symbols: `net_ratelimit`; parsers `in_aton`, `in4_pton`, `in6_pton`, `inet_pton_with_scope`; helpers `inet_addr_is_any`, `inet_proto_csum_replace4`, `inet_proto_csum_replace16`, `inet_proto_csum_replace_by_diff`.
- Dependencies: generic kernel string/parsing helpers, IPv6 address typing, netdevice lookup for scoped link-local IPv6, checksum helpers, skb checksum mode.
- Integration role: shared utility layer used by broader networking code without requiring direct dependency on full protocol stacks for every consumer.
- Risks: parser state machines are strict and easy to misuse if delimiters/lengths are wrong; `inet_pton_with_scope()` only resolves IPv6 scope when link-local and may fall back from interface name to numeric scope id.
- Study notes: `in6_pton()` is the densest part here; checksum helpers differ subtly depending on `CHECKSUM_PARTIAL` vs `CHECKSUM_COMPLETE` and whether pseudoheader updates are involved.

## `sources/bpf-next/net/mpls/af_mpls.c`
- Purpose: core AF_MPLS implementation for Linux MPLS forwarding, LFIB route management, per-netns/per-device MPLS configuration, rtnetlink control plane, and packet receive/transmit path.
- Important symbols/config: `MAX_MPLS_ROUTE_MEM` caps per-route allocation; `MAX_MP_SELECT_LABELS` bounds entropy/hash inspection; sysctls `platform_labels`, `ip_ttl_propagate`, `default_ttl`; per-device sysctl `input`; `mpls_route_config` is the parsed netlink route spec.
- Data path: `mpls_forward()` decodes top label, looks up `mpls_route`, selects nexthop via `mpls_select_multipath()`, decrements TTL, optionally does PHP via `mpls_egress()`, pushes replacement labels, and transmits with `neigh_xmit()`.
- Control plane: `rtm_to_route_config()`, `mpls_route_add()`, `mpls_route_del()`, `mpls_dump_routes()`, `mpls_getroute()`, and `rtmsg_lfib()` implement add/delete/query/dump/notify for MPLS routes through rtnetlink.
- Concurrency/dependencies: route table is RCU-published and seqcount-protected for readers; mutations use `net->mpls.platform_mutex`; nexthop liveness updates come from netdevice notifier events and are read with `READ_ONCE()`.
- Integration role: central glue for MPLS with netdevice lifecycle, netns lifecycle, sysctl, packet-type registration, rtnl family ops, and optional GRE encapsulation ops.
- Risks/study notes: high complexity around RCU plus cloned route replacement during `NETDEV_UNREGISTER`; label parsing is strict and rejects reserved/invalid encodings; multipath selection hashes only up to 4 labels plus limited IP payload context; route resizing prepopulates implicit-null labels 0/2 on loopback and must preserve notifier/RCU correctness.

## `sources/bpf-next/net/mpls/internal.h`
- Purpose: private MPLS shared definitions for route/nexthop layout, stats helpers, label decoding, and internal helper prototypes.
- Important symbols/config: `MAX_NEW_LABELS` limits userspace-provided outgoing label stacks; `LABEL_NOT_SPECIFIED` is `1 << 20`; `enum mpls_payload_type` distinguishes IPv4/IPv6/unspecified payload; `enum mpls_ttl_propagation` encodes default/enabled/disabled behavior.
- Layout: `struct mpls_route` stores route metadata plus inline `struct mpls_nh[]`; `MPLS_NH_VIA_OFF()` and `MPLS_NH_SIZE()` compute aligned storage for labels and `via` address blobs in the same allocation.
- Stats: `MPLS_INC_STATS_LEN` and `MPLS_INC_STATS` are architecture-sensitive, using `u64_stats_sync` on 32-bit and per-CPU atomics on wider systems.
- Dependencies: relies on `<net/mpls.h>`, RCU access to `dev->mpls_ptr`, and kernel MPLS label bit masks for `mpls_entry_decode()`.
- Integration role: ABI-relevant internal memory layout contract used heavily by `af_mpls.c` and tunnel/GSO helpers.
- Risks/study notes: the inline flexible-array packing is performance-friendly but easy to misuse; `for_nexthops`/`change_nexthops` macros hide pointer arithmetic; any layout change must preserve alignment assumptions used by route allocation and copy/update paths.

## `sources/bpf-next/net/mpls/mpls_gso.c`
- Purpose: MPLS generic segmentation offload support for unicast and multicast MPLS Ethernet protocol types.
- Important symbols/config: `mpls_gso_segment()` unwraps the outer MPLS label stack, segments the inner packet with device `mpls_features`, then re-prepends the MPLS/MAC headers onto each produced segment.
- Dependencies: requires inner network header state (`skb_inner_network_header_was_set()`), generic GSO helpers (`skb_mac_gso_segment()`), and `skb_gso_error_unwind()` for rollback.
- Integration role: registers `packet_offload` handlers for `ETH_P_MPLS_UC` and `ETH_P_MPLS_MC` at module init; soft dependency is referenced by MPLS IP tunnel module.
- Risks/study notes: segmentation fails fast if inner header bookkeeping is missing or MPLS header length is not a positive multiple of `MPLS_HLEN`; correctness depends on preserving MAC header offsets and protocol fields across unwind/rewrap.

## `sources/bpf-next/net/mpls/mpls_iptunnel.c`
- Purpose: MPLS light-weight tunnel encapsulation module, allowing routes to push MPLS labels using the generic LWT infrastructure.
- Important symbols/config: netlink policy exposes `MPLS_IPTUNNEL_DST` and optional `MPLS_IPTUNNEL_TTL`; `mpls_build_state()` parses labels and derives TTL propagation mode; `mpls_xmit()` performs encapsulation and neighbor transmission.
- TTL logic: tunnel-level TTL `0` means propagate from inner IP header; nonzero means fixed TTL and sets `MPLS_TTL_PROP_DISABLED`; `MPLS_TTL_PROP_DEFAULT` defers to global per-netns MPLS settings.
- Dependencies: uses `lwtunnel_state`, `dst_entry` routing info, IPv4/IPv6 gateway resolution, and shared helpers from `internal.h` for MTU/stats/output validation.
- Integration role: adds `LWTUNNEL_ENCAP_MPLS` ops, fills/compares serialized encap state for netlink, and transmits MPLS over normal routed output devices.
- Risks/study notes: only AF_INET/AF_INET6 route families are handled; gateway-neighbor choice has special 6PE handling for v4-mapped IPv6 gateways; headroom/MTU checks are explicit but encapsulation assumes valid IP headers on input.

## `sources/bpf-next/net/mptcp/Kconfig`
- Purpose: Kconfig entry point for Multipath TCP feature selection and related subfeatures/tests.
- Important symbols/config: `CONFIG_MPTCP` depends on `INET` and selects `SKB_EXTENSIONS`, `CRYPTO_LIB_SHA256`, and `CRYPTO_LIB_UTILS`; `CONFIG_MPTCP_IPV6` requires built-in IPv6; `CONFIG_INET_MPTCP_DIAG` follows `INET_DIAG`; `CONFIG_MPTCP_KUNIT_TEST` builds crypto/token KUnit tests.
- Integration role: gates the whole `net/mptcp` subtree and its optional observability/test features.
- Risks/study notes: `MPTCP_IPV6` is `bool` with `depends on IPV6=y`, so no modular IPv6 support path here; KUnit text documents tests as dev-only, not production.

## `sources/bpf-next/net/mptcp/Makefile`
- Purpose: build wiring for the MPTCP subsystem and optional satellite objects.
- Important symbols/config: `mptcp-y` aggregates the main subsystem objects into `mptcp.o`; `mptcp_diag.o` depends on `CONFIG_INET_MPTCP_DIAG`; KUnit test modules are `mptcp_crypto_test.o` and `mptcp_token_test.o`; `bpf.o` is built under `CONFIG_BPF_SYSCALL`.
- Integration role: shows the compilation boundaries and that most MPTCP code is a single aggregate object, while diagnostics/tests/BPF hooks are separate objects.
- Risks/study notes: object list gives a useful study map for subsystem layering; missing files here should not be inferred, but this list identifies where public hooks in the provided files likely connect.

## `sources/bpf-next/net/mptcp/bpf.c`
- Purpose: minimal BPF integration for MPTCP, exposing a helper to retrieve the owning MPTCP socket from a subflow and registering a BTF fmod_ret kfunc set.
- Important symbols/config: `bpf_mptcp_sock_from_subflow()` checks full socket/TCP/MPTCP state before returning `mptcp_sk(mptcp_subflow_ctx(sk)->conn)`; `bpf_mptcp_fmodret_ids` currently contains `update_socket_protocol`.
- Dependencies: `protocol.h`, BTF kfunc infrastructure, and MPTCP subflow context accessors.
- Integration role: enables BPF-side introspection/modification points tied to MPTCP protocol hooks.
- Risks/study notes: extremely small surface area here; correctness depends on `sk_is_mptcp(sk)` meaning a subflow socket with valid `mptcp_subflow_ctx()`.

## `sources/bpf-next/net/mptcp/crypto.c`
- Purpose: SHA-256 based key derivation and HMAC primitives used by MPTCP handshakes and authentication.
- Important symbols/config: `mptcp_crypto_key_sha()` hashes a 64-bit key and derives the token from digest word 0 and the IDSN from digest words 6-7; `mptcp_crypto_hmac_sha()` computes SHA-256 HMAC over two 64-bit keys plus caller-provided message bytes.
- Dependencies: `crypto/sha2.h`, `sha256()`, and `hmac_sha256_usingrawkey()`.
- Integration role: foundational crypto helper for MP_CAPABLE/MP_JOIN option logic and token generation.
- Risks/study notes: endianness is explicit with big-endian input packing; IDSN extraction uses a cast into the digest buffer, so layout assumptions matter; only HMAC symbol is conditionally exported for KUnit modules.

## `sources/bpf-next/net/mptcp/crypto_test.c`
- Purpose: KUnit coverage for `mptcp_crypto_hmac_sha()` using fixed test vectors.
- Important symbols/config: `tests[]` provides hex-encoded key/message/result fixtures; `mptcp_crypto_test_basic()` reconstructs two 64-bit keys plus two 32-bit nonces and checks the resulting 32-byte HMAC rendered as hex.
- Dependencies: KUnit and `protocol.h` declarations for the crypto helper.
- Integration role: development-time regression test for MPTCP crypto correctness.
- Risks/study notes: the fixture data is stored as ASCII bytes, then reinterpreted with endian casts, so reading it carefully is necessary; comments note RFC 4231 vectors were not reusable due to MPTCP size constraints.

## `sources/bpf-next/net/mptcp/ctrl.c`
- Purpose: per-network-namespace MPTCP control plane state, sysctl registration, feature toggles, scheduler/path-manager selection, and active-side blackhole fallback policy.
- Important symbols/config: `struct mptcp_pernet` stores enable bits, timeouts, checksum mode, PM/scheduler names, and blackhole state; sysctls under `net/mptcp` include `enabled`, `checksum_enabled`, `pm_type`, `scheduler`, `path_manager`, `blackhole_timeout`, `syn_retrans_before_tcp_fallback`, and others.
- Blackhole logic: `mptcp_active_disable()` increments exponential backoff state; `mptcp_active_should_disable()` computes disable windows capped at `2^6 * blackhole_timeout`; `mptcp_active_enable()` resets after successful non-loopback connection.
- Dependencies: sysctl APIs, pernet registration, scheduler/PM registries, and MIB counters.
- Integration role: central policy/config entry point consumed by option emission, PM selection, and connection fallback decisions.
- Risks/study notes: sysctl setters validate names by lookup under RCU, not by storing refs; `pm_type` and `path_manager` are kept in sync manually; blackhole state uses explicit memory barriers and is subtle concurrency-wise.

## `sources/bpf-next/net/mptcp/diag.c`
- Purpose: attaches MPTCP subflow-specific information to inet_diag ULP reporting for TCP sockets carrying the MPTCP ULP.
- Important symbols/config: `subflow_get_info()` emits nested `INET_ULP_INFO_MPTCP` attributes such as local/remote tokens, IDs, flags, and optionally mapping/sequence counters for `CAP_NET_ADMIN`; `subflow_get_info_size()` sizes the payload.
- Dependencies: `inet_csk(sk)->icsk_ulp_data`, `lock_sock_fast()`, RCU, netlink attribute helpers, and `protocol.h`.
- Integration role: `mptcp_diag_subflow_init()` plugs these callbacks into `struct tcp_ulp_ops`, augmenting existing TCP diag behavior rather than defining a separate protocol family.
- Risks/study notes: the code intentionally skips listeners; locking is mixed fast-socket-lock plus RCU because subflow ULP state can disappear; the admin-only branch exposes sequence mapping internals that are sensitive but useful for debugging.

## `sources/bpf-next/net/mptcp/fastopen.c`
- Purpose: bridges TCP Fast Open receive-side data into the MPTCP-level receive queue during MPTFO handshake setup.
- Important symbols/config: `mptcp_fastopen_subflow_synack_set_params()` detaches the TFO skb from the subflow receive queue, adjusts `copied_seq` and `ssn_offset`, rewrites `MPTCP_SKB_CB` mapping metadata, and requeues the skb on the MPTCP socket.
- Dependencies: subflow and connection sockets, skb ownership/forward-memory helpers, and `protocol.h`.
- Integration role: special-case handoff so early TFO payload becomes visible at the MPTCP connection layer without belonging to the MPTCP sequence space.
- Risks/study notes: comments explain the key semantic mismatch: copied fast-open bytes are not in MPTCP DSN space; this path assumes one skb is present on the receive queue and warns otherwise.

## `sources/bpf-next/net/mptcp/mib.c`
- Purpose: defines the printable MPTCP SNMP-style counter names and exports `/proc`-style sequence output aggregation.
- Important symbols/config: `mptcp_snmp_list[]` maps user-visible names to `enum linux_mptcp_mib_field`; `mptcp_mib_alloc()` lazily allocates per-CPU stats storage; `mptcp_seq_show()` prints the names and current totals.
- Dependencies: SNMP helper APIs, `struct net->mib.mptcp_statistics`, and the enum in `mib.h`.
- Integration role: observability/reporting surface for many events emitted across the subsystem.
- Risks/study notes: lazy allocation means all increment macros must tolerate `NULL`; the published counter order is ABI-like for procfs consumers and should remain stable.

## `sources/bpf-next/net/mptcp/mib.h`
- Purpose: declares MPTCP MIB counter IDs, storage shape, and inline increment/decrement helpers.
- Important symbols/config: `enum linux_mptcp_mib_field` is the canonical metric index list; `struct mptcp_mib` wraps the per-CPU counter array; `MPTCP_ADD_STATS`, `MPTCP_INC_STATS`, `__MPTCP_INC_STATS`, and `MPTCP_DEC_STATS` all guard against unallocated stats.
- Dependencies: SNMP macros from `<net/inet_common.h>` and per-net `mptcp_statistics`.
- Integration role: shared metrics contract used throughout `ctrl.c`, `options.c`, `pm.c`, and elsewhere.
- Risks/study notes: enum ordering matters because it indexes both storage and the name table in `mib.c`; comments on many entries are the best concise semantic reference for what each counter means.

## `sources/bpf-next/net/mptcp/mptcp_diag.c`
- Purpose: SOCK_DIAG handler for whole MPTCP sockets, including dump-all and dump-one operations.
- Important symbols/config: `mptcp_diag_dump()` iterates live MPTCP sockets via token table; `mptcp_diag_dump_listeners()` separately walks TCP listen hash buckets to surface MPTCP listeners; `mptcp_diag_get_info()` fills queue lengths and optional `mptcp_info`.
- Dependencies: inet_diag infrastructure, token lookup/iteration helpers, listener hash tables from TCP, and netlink capability checks.
- Integration role: protocol-specific diagnostics for `IPPROTO_MPTCP`, complementing the TCP ULP subflow diagnostics from `diag.c`.
- Risks/study notes: listener dumping is careful about ULP name `"mptcp"` and cross-netns ownership; callback state in `cb->ctx` tracks both token-table and listen-hash iteration positions; dump sizing includes some slack (`+ 64`) rather than a strictly derived bound.

## `sources/bpf-next/net/mptcp/mptcp_pm_gen.c`
- Purpose: auto-generated generic-netlink policy and ops table for the MPTCP path-manager userspace API.
- Important symbols/config: `mptcp_pm_address_nl_policy` defines the nested endpoint schema; per-command policy tables cover add/del/get/flush/set-limits/get-limits/set-flags/announce/remove/subflow-create/subflow-destroy; `mptcp_pm_nl_ops[11]` binds commands to handlers.
- Dependencies: generated from `Documentation/netlink/specs/mptcp_pm.yaml`, uses `uapi/linux/mptcp_pm.h`, and expects handler implementations elsewhere.
- Integration role: stable parsing/validation layer between generic netlink and PM control code.
- Risks/study notes: every op uses `GENL_DONT_VALIDATE_STRICT`, so handler-side validation still matters; generated file should not be manually edited and effectively forms part of the userspace ABI.

## `sources/bpf-next/net/mptcp/mptcp_pm_gen.h`
- Purpose: header companion to the generated PM netlink code, exporting policies, ops table, and handler prototypes.
- Important symbols/config: extern declarations for all nested policy arrays and `mptcp_pm_nl_ops[11]`; prototypes for each `mptcp_pm_nl_*` doit/dumpit handler.
- Dependencies: generic netlink headers and `uapi/linux/mptcp_pm.h`.
- Integration role: compile-time contract between generated netlink scaffolding and handwritten PM handler implementations such as `pm_kernel.c`.
- Risks/study notes: because it is generated, consumers should treat names/signatures as spec-derived ABI, not ad hoc local declarations.

## `sources/bpf-next/net/mptcp/options.c`
- Purpose: full MPTCP TCP-option parser, option selection logic for outgoing packets, DSS/window/checksum handling, and receive-side MPTCP state updates driven by parsed options.
- Important symbols/config: `mptcp_parse_option()` handles MP_CAPABLE, MP_JOIN, DSS, ADD_ADDR, RM_ADDR, MP_PRIO, MP_FASTCLOSE, MP_FAIL, and MP_RST; `mptcp_syn_options()`, `mptcp_synack_options()`, and `mptcp_established_options()` choose emitted options; `mptcp_write_options()` serializes them.
- Receive path role: `mptcp_incoming_options()` parses skb options, validates/adds ADD_ADDR HMACs, advances connection ACK/window state, updates DATA_FIN, and attaches `SKB_EXT_MPTCP` mapping metadata for payload-carrying packets.
- Data structures/deps: leans on `struct mptcp_options_received`, `struct mptcp_out_options`, `struct mptcp_ext`, `protocol.h`, SHA/HMAC helpers, tracepoints, and many PM callbacks.
- Integration role: this is the protocol-encoding core joining handshake state, PM signaling, checksum policy, fallback handling, and per-packet sequence accounting.
- Risks/study notes: very dense state machine with many mutual-exclusion rules; parser intentionally accepts some checksum-size mismatches so later code can enforce RFC behavior with resets/fallback; 64-bit sequence expansion and shared receive-window logic are subtle and concurrency-sensitive; study `mptcp_established_options()` and `mptcp_write_options()` together because they must stay consistent.

## `sources/bpf-next/net/mptcp/pm.c`
- Purpose: common path-manager runtime logic shared by kernel and userspace PMs: address comparison, ADD_ADDR retransmission tracking, signal scheduling, PM work dispatch, subflow lifecycle hooks, and PM registry.
- Important symbols/config: global PM registry `mptcp_pm_list`; per-connection ADD_ADDR retry entries `struct mptcp_pm_add_entry`; timer logic retries up to `ADD_ADDR_RETRANS_MAX`; helper predicates manage address-family compatibility, equality, and local/remote address extraction.
- Integration role: sits between option signaling (`options.c`), per-connection PM state in `mptcp_sock`, and specific PM backends such as kernel PM or userspace PM.
- Event/work flow: functions like `mptcp_pm_fully_established()`, `mptcp_pm_subflow_established()`, `mptcp_pm_add_addr_received()`, `mptcp_pm_rm_addr_received()`, and `mptcp_pm_worker()` convert protocol events into PM actions or deferred work bits.
- Dependencies: heavy use of `protocol.h`, MIB stats, connection/subflow lists, timers, RCU, and backend hooks such as `__mptcp_pm_kernel_worker()`.
- Risks/study notes: PM state is split across socket lock, PM spinlock, and timers; address-signal bookkeeping (`addr_signal`, anno list, counters) is easy to desynchronize; retry timer logic adapts to active subflow RTOs and can affect signaling latency materially.

## `sources/bpf-next/net/mptcp/pm_kernel.c`
- Purpose: built-in kernel path manager backend with per-netns endpoint database, generic-netlink handlers, endpoint-driven subflow/signal orchestration, and kernel-PM-specific worker logic.
- Important symbols/config: `struct pm_nl_pernet` stores endpoint list, ID bitmap, counters, and limits; defaults are set in `pm_nl_init_net()` with `limit_extra_subflows = 2`; endpoint caps are bounded by `MPTCP_PM_ADDR_MAX` (`8`).
- Netlink/control role: implements handlers declared in `mptcp_pm_gen.h` for add/delete/flush/get/dump/set-limits/set-flags; validates endpoint flag combinations, allocates endpoint IDs, and optionally creates per-endpoint kernel listen sockets for port-signaled endpoints.
- Runtime PM role: `mptcp_pm_create_subflow_or_signal_addr()` decides when to announce addresses or create subflows based on endpoint flags (`SIGNAL`, `SUBFLOW`, `FULLMESH`, `LAMINAR`), remote-deny-ID0 state, and per-connection counters/bitmaps.
- Dependencies: generic netlink, pernet ops, endpoint address parsing/fill helpers from elsewhere, PM common layer in `pm.c`, and core MPTCP socket/subflow helpers.
- Risks/study notes: many moving parts around ID0 special handling, endpoint replacement, RCU-protected endpoint list mutation, and synchronizing endpoint removal with live connections; the listen-socket creation path reassigns lock classes to avoid lockdep issues, which is a nontrivial kernel-integration detail.

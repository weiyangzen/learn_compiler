# Research: sources/bpf-next/net/core/filter.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/net/core/filter.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/net/core/filter.c/chunk-ddbb90548473-00001-of-00002_research.md` |
| 2 | 262144-349245 | `Docs/researches/chunks/sources/bpf-next/net/core/filter.c/chunk-ddbb90548473-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ddbb90548473-00001-of-00002`

## `sources/bpf-next/net/core/filter.c`

Partial view of a large Linux networking/BPF core file. This chunk implements socket filter handling, classic BPF to eBPF migration, many BPF helper functions for `sk_buff`, XDP, socket ops, sockmap/sk_msg, cgroup hooks, LWT/SEG6, FIB/MTU lookup, TCP syncookie helpers, and verifier-facing access/prototype dispatch.

Purpose:
- Runs and manages socket filters via `sk_filter_trim_cap()`, `sk_attach_filter()`, `sk_attach_bpf()`, `sk_reuseport_attach_*()`.
- Validates classic BPF programs with `bpf_check_classic()` and `check_load_and_stores()`.
- Converts cBPF `struct sock_filter` programs into eBPF `struct bpf_insn` using `bpf_convert_filter()`, `convert_bpf_extensions()`, and `convert_bpf_ld_abs()`.
- Exposes BPF helper implementations plus `struct bpf_func_proto` metadata used by the verifier to decide helper availability and argument types.
- Provides verifier access control and context conversion for `__sk_buff`, `xdp_md`, `bpf_sock`, `bpf_sock_addr`, `bpf_sock_ops`, `sk_msg_md`, flow dissector contexts, TCP/XDP socket wrappers, etc.

Important symbols/configuration:
- ABI/layout guards: `static_assert(sizeof(struct bpf_fib_lookup) == 64)`, many `BUILD_BUG_ON()` checks tying BPF-visible structs to kernel internals.
- Classic filter pipeline: `bpf_prog_create()`, `bpf_prog_create_from_user()`, `bpf_prepare_filter()`, `bpf_migrate_filter()`, `bpf_prog_destroy()`.
- Socket filter memory/refcounting: `sk_filter_charge()`, `sk_filter_uncharge()`, `sk_filter_release()`, RCU release callbacks.
- Packet mutation helpers: `bpf_skb_store_bytes`, checksum helpers, VLAN push/pop, protocol/head/tail/room adjustment, redirects, tunnel key/opts, xfrm, SEG6.
- XDP helpers: adjust head/tail/meta, load/store bytes, redirect, redirect map, generic redirect, flush handling.
- Lookup helpers: FIB lookup for IPv4/IPv6, socket lookup TCP/UDP, MTU check.
- Sockopt helpers: BPF-mediated `setsockopt`/`getsockopt` for `SOL_SOCKET`, `SOL_TCP`, `SOL_IP`, `SOL_IPV6`, with attach-type-specific gating.
- Feature gates: extensive `CONFIG_INET`, `CONFIG_IPV6`, `CONFIG_SYN_COOKIES`, `CONFIG_XFRM`, `CONFIG_IPV6_SEG6_BPF`, `CONFIG_LWTUNNEL_BPF`, `CONFIG_CGROUP_NET_CLASSID`, `CONFIG_SOCK_CGROUP_DATA`, `CONFIG_DEBUG_NET`, BTF-related options.

Dependencies:
- Deeply depends on Linux networking internals: `sk_buff`, `sock`, `net_device`, routing/FIB, neighbour tables, TCP/UDP/IPv6, XDP, cgroups, tunnel metadata, SEG6, XFRM, sockmap/skmsg, netfilter conntrack BTF hooks.
- Depends on BPF core/verifier APIs: `struct bpf_prog`, `struct bpf_func_proto`, helper IDs, map redirect ops, BTF IDs, runtime/JIT selection, verifier access metadata.
- Uses RCU, per-CPU redirect state, static keys, refcounts, socket memory accounting, skb checksum/offload helpers.

Integration role:
- This file is a central bridge between BPF programs and the network stack.
- It defines which helpers each program type can call through dispatchers such as `sk_filter_func_proto()`, `tc_cls_act_func_proto()`, `xdp_func_proto()`, `sock_ops_func_proto()`, `sk_msg_func_proto()`, `lwt_*_func_proto()`.
- It also defines verifier access policy for context structs, controlling which fields are readable/writable and what register types packet pointers become.
- Runtime packet paths use its redirect, skb mutation, XDP redirect flush, socket assignment, and filter execution utilities.

Risks:
- Many helpers mutate packet data or skb metadata; verifier invalidation is tracked by `bpf_helper_changes_pkt_data()`. Missing a helper here could allow stale packet pointer assumptions.
- cBPF conversion is security-sensitive: jump offset remapping, stack slot validation, div/mod-by-zero behavior, ancillary load conversion, and bounds checks all protect kernel execution.
- Packet mutation helpers must maintain checksum, GSO, dst, skb header offsets, hash, and data pointer invariants. Several helpers explicitly recompute data pointers after mutation.
- Redirect paths own or free skb/xdp frames on error; lifetime mistakes can cause leaks, double frees, or packet loss.
- Socket lookup helpers carefully handle refcounted vs RCU-free sockets; misuse requires matching `bpf_sk_release`.
- Sockopt helpers are constrained by attach type and socket lock assumptions; re-entrancy is explicitly guarded for TCP congestion control and `TCP_NODELAY`.

Study notes:
- Read this file alongside BPF verifier code and public UAPI structs; many functions enforce the ABI between BPF-visible context layouts and internal kernel structs.
- The helper prototype tables are as important as helper bodies: they define where helpers are legal and how arguments are verified.
- For packet-data changes, trace the full pattern: make writable/unclone, mutate, update checksum/hash/GSO/header offsets, call `bpf_compute_data_pointers()`.
- This is only the first chunk; the visible code ends inside `bpf_convert_ctx_access()`, so later context-conversion cases and file-level ops are not visible here.

### Chunk 2: `chunk-ddbb90548473-00002-of-00002`

## `sources/bpf-next/net/core/filter.c`

This chunk implements much of the network BPF verifier/runtime glue for converting user-visible BPF context structs into real kernel layout accesses. The main pattern is `*_convert_ctx_access()`: the verifier has already accepted an access to a stable UAPI context like `struct __sk_buff`, `xdp_md`, `bpf_sock`, `bpf_sock_addr`, `bpf_sock_ops`, `sk_msg_md`, `sk_reuseport_md`, or `bpf_sk_lookup`; these functions rewrite that access into one or more BPF instructions loading/storing the corresponding internal kernel fields.

Important symbols include `bpf_convert_ctx_access`, `bpf_sock_convert_ctx_access`, `tc_cls_act_convert_ctx_access`, `xdp_convert_ctx_access`, `sock_addr_convert_ctx_access`, `sock_ops_convert_ctx_access`, `sk_skb_convert_ctx_access`, `sk_msg_convert_ctx_access`, `sk_reuseport_convert_ctx_access`, and `sk_lookup_convert_ctx_access`. They depend heavily on `offsetof`, `offsetofend`, `sizeof_field`, `bpf_target_off`, `BPF_LDX_MEM`, `BPF_EMIT_STORE`, `BPF_RAW_INSN`, and `BUILD_BUG_ON` to preserve ABI assumptions while targeting actual kernel structs. Several conversions are configuration-sensitive: `CONFIG_NET_SCHED`, `CONFIG_NET_RX_BUSY_POLL`, `CONFIG_IPV6`, `CONFIG_SOCK_RX_QUEUE_MAPPING`, `CONFIG_INET`, and `CONFIG_SYN_COOKIES` alter generated behavior or return zero/unsupported values when features are absent.

The verifier operation tables bind these conversion functions to BPF program types: socket filter, TC cls/act, XDP, cgroup skb/sock/sock_addr, LWT, sock_ops, sk_skb, sk_msg, flow dissector, reuseport, and socket lookup. These `struct bpf_verifier_ops` and `struct bpf_prog_ops` instances are the integration points that tell the generic verifier which helpers, access rules, prologues, BTF access handlers, and test-run implementations apply to each networking BPF program type.

The chunk also implements socket filter management via `sk_detach_filter()` and `sk_get_filter()`, including lock-aware RCU access to `sk->sk_filter`, export of detached filters, and compatibility dumping of original classic BPF programs through `orig_prog`.

The reuseport section provides `bpf_run_sk_reuseport()`, `sk_select_reuseport`, packet byte loading helpers, valid-access checks, and context conversion. It enforces that selected sockets belong to the same reuseport group and reports protocol/family/address mismatches with specific errors. `sk_reuseport_is_valid_access()` is notable because it annotates verifier register types for packet pointers, socket pointers, and nullable migrating sockets.

The socket lookup section under `CONFIG_INET` exposes `bpf_sk_lookup_assign()` and validates selected sockets for protocol, family, TCP listen state, UDP close state, replacement flags, and reuseport suppression. `sk_lookup_is_valid_access()` permits read-only field access, supports narrowing, and preserves backward-compatible access to padding around `remote_port`.

The later part defines BTF/kfunc-facing socket helpers: `bpf_skc_to_tcp6_sock`, `bpf_skc_to_tcp_sock`, `bpf_skc_to_tcp_timewait_sock`, `bpf_skc_to_tcp_request_sock`, `bpf_skc_to_udp6_sock`, `bpf_skc_to_unix_sock`, `bpf_skc_to_mptcp_sock`, and `bpf_sock_from_file`. These return typed BTF pointers or null after checking protocol, family, state, and socket kind. `bpf_sk_base_func_proto()` gates several of these conversions behind `CAP_PERFMON` through `bpf_token_capable()`.

The kfunc area registers dynptr and networking mutation helpers: `bpf_dynptr_from_skb`, `bpf_dynptr_from_skb_meta`, `bpf_dynptr_from_xdp`, `bpf_sock_addr_set_sun_path`, `bpf_sk_assign_tcp_reqsk`, `bpf_sock_ops_enable_tx_tstamp`, `bpf_xdp_pull_data`, and `bpf_sock_destroy`. Registration happens through `BTF_KFUNCS_START`, `btf_kfunc_id_set`, and `late_initcall()` for selected program types. These are ABI-relevant because availability is tied to BTF IDs, program type, and sometimes attach type filters.

Key risks are layout drift, endian behavior, and verifier/runtime mismatch. Many fields assume exact sizes or offsets; `BUILD_BUG_ON` catches some but not all semantic changes. Several paths synthesize zero values when optional kernel features are disabled, which can silently change program behavior across configs. Temporary-register macros use `BPF_REG_9` and decrement to avoid clobbering source/destination registers; mistakes here would corrupt generated BPF instruction streams. Null handling is also uneven by necessity: some conversions explicitly guard nullable `skb` or IPv6 pointers, while others rely on verifier/program-type guarantees outside this chunk.

Study notes: read this as a translation layer between stable BPF context ABI and unstable kernel internals. Track each `case offsetof(...)` as a field contract. Pay special attention to where writes are allowed, where narrowing is allowed, where `target_size` is set, and where register types are annotated for the verifier. The kfunc registration tables are the map from implementation to program-type availability.

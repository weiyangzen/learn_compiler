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

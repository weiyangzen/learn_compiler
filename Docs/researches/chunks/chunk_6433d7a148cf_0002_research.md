# Chunk Research: chunk_6433d7a148cf_0002

Source path: `sources/linux/tools/include/uapi/linux/bpf.h`
Line range: 6945-7704

## Scope

This chunk is the closing portion of the Linux UAPI BPF header. It starts in the trailing comment and packet metadata fields of `struct bpf_sock_ops`, then defines sock-ops callback flags, sock-ops operation IDs, TCP state/setsockopt constants, BPF context structures, helper flag enums, CO-RE relocation metadata, timer/kfunc flags, iterator state, and the final `#endif /* _UAPI__LINUX_BPF_H__ */`.

The content is ABI-facing C declarations rather than executable implementation. The API surface is made of enum constants, structs, macros, unions, padding fields, packed/aligned attributes, and comments that document helper contracts for kernel and userspace BPF consumers.

## APIs And Data Defined

- `struct bpf_sock_ops` fields visible in this range add packet data pointers and packet metadata for sock-ops programs: `skb_data`, `skb_data_end`, `skb_len`, `skb_tcp_flags`, and `skb_hwtstamp`. The chunk closes the struct at line 6975.
- Sock-ops callback flag constants define bits for enabling callback families: `BPF_SOCK_OPS_RTO_CB_FLAG`, `BPF_SOCK_OPS_RETRANS_CB_FLAG`, `BPF_SOCK_OPS_STATE_CB_FLAG`, `BPF_SOCK_OPS_RTT_CB_FLAG`, `BPF_SOCK_OPS_PARSE_ALL_HDR_OPT_CB_FLAG`, `BPF_SOCK_OPS_PARSE_UNKNOWN_HDR_OPT_CB_FLAG`, `BPF_SOCK_OPS_WRITE_HDR_OPT_CB_FLAG`, and `BPF_SOCK_OPS_ALL_CB_FLAGS`.
- Socket callback feature bits define `SK_BPF_CB_TX_TIMESTAMPING` and `SK_BPF_CB_MASK`.
- The main sock-ops operation enum defines callback/operator IDs from `BPF_SOCK_OPS_VOID` through `BPF_SOCK_OPS_TSTAMP_SENDMSG_CB`. These cover connection setup, RTO/retransmit/state/RTT callbacks, TCP option parsing/reserving/writing, and timestamping send/ack phases.
- BPF-visible TCP state constants mirror kernel TCP states from `BPF_TCP_ESTABLISHED` through `BPF_TCP_BOUND_INACTIVE`, with `BPF_TCP_MAX_STATES` kept as the terminal sentinel.
- TCP/BPF socket option constants define `TCP_BPF_IW`, `TCP_BPF_SNDCWND_CLAMP`, `TCP_BPF_DELACK_MAX`, `TCP_BPF_RTO_MIN`, `TCP_BPF_SYN`, `TCP_BPF_SYN_IP`, `TCP_BPF_SYN_MAC`, `TCP_BPF_SOCK_OPS_CB_FLAGS`, `SK_BPF_CB_FLAGS`, and `SK_BPF_BYPASS_PROT_MEM`.
- Header-option helper flags and arguments include `BPF_LOAD_HDR_OPT_TCP_SYN`, `BPF_WRITE_HDR_TCP_CURRENT_MSS`, and `BPF_WRITE_HDR_TCP_SYNACK_COOKIE`.
- Context and value structs include `bpf_perf_event_value`, `bpf_cgroup_dev_ctx`, `bpf_raw_tracepoint_args`, `bpf_fib_lookup`, `bpf_redir_neigh`, `bpf_flow_keys`, `bpf_func_info`, `bpf_line_info`, `bpf_sysctl`, `bpf_sockopt`, `bpf_pidns_info`, `bpf_sk_lookup`, `btf_ptr`, `bpf_core_relo`, `bpf_iter_num`, and `bpf_insn_array_value`.
- Opaque BPF object structs include `bpf_spin_lock`, `bpf_timer`, `bpf_task_work`, `bpf_wq`, `bpf_dynptr`, `bpf_list_head`, `bpf_list_node`, `bpf_rb_root`, `bpf_rb_node`, and `bpf_refcount`. Their field contents are intentionally opaque fixed-size storage used to preserve ABI layout and alignment.
- Networking/helper enums define device-cgroup access/device type bits, FIB lookup flags and return codes, MTU check flags/return codes, task FD attachment types, flow dissector flags, BTF formatting flags, CO-RE relocation kinds, timer flags, and kfunc flags.
- Line-info helper macros `BPF_LINE_INFO_LINE_NUM(line_col)` and `BPF_LINE_INFO_LINE_COL(line_col)` extract packed line number and column values from `struct bpf_line_info::line_col`.

## Control Flow

There is no direct runtime control flow in this chunk. The declarations encode control-flow contracts that kernel BPF dispatchers, helpers, loaders, verifiers, and BPF programs use.

Sock-ops control flow is expressed through `struct bpf_sock_ops::op` values and callback flags. A program can request callback families with `bpf_sock_ops_cb_flags_set()` or related sock options, then the kernel invokes the program under operation IDs such as `BPF_SOCK_OPS_RTO_CB`, `BPF_SOCK_OPS_PARSE_HDR_OPT_CB`, `BPF_SOCK_OPS_HDR_OPT_LEN_CB`, or `BPF_SOCK_OPS_WRITE_HDR_OPT_CB`. The packet metadata fields visible here are valid only in particular callback phases documented by the comments.

The TCP option-writing flow is a two-phase contract. `BPF_SOCK_OPS_HDR_OPT_LEN_CB` lets a program reserve option space, and `BPF_SOCK_OPS_WRITE_HDR_OPT_CB` lets it write into an outgoing TCP header after the kernel and earlier BPF programs have written their options. `BPF_SOCK_OPS_PARSE_HDR_OPT_CB` handles incoming options or already-written outgoing options via helper calls such as `bpf_load_hdr_opt()`.

FIB and MTU helper control flow is represented by input/output structs plus return-code enums. A BPF program fills fields in `struct bpf_fib_lookup` and passes flags such as `BPF_FIB_LOOKUP_DIRECT`, `BPF_FIB_LOOKUP_OUTPUT`, `BPF_FIB_LOOKUP_TBID`, `BPF_FIB_LOOKUP_SRC`, or `BPF_FIB_LOOKUP_MARK`; the helper returns `BPF_FIB_LKUP_RET_*` and mutates output fields such as `ifindex`, source/destination gateway addresses, VLAN fields, MAC addresses, MTU result, and route metric. `bpf_check_mtu()` similarly returns `BPF_MTU_CHK_RET_*`.

CO-RE control flow is loader/verifier oriented. LLVM emits `struct bpf_core_relo` records with a `kind` from `enum bpf_core_relo_kind`; libbpf interprets the access string and target BTF data, then patches BPF instructions or verifies type/field/enum availability for the target kernel.

## State And Data Effects

- The declarations themselves have no mutable state, but they define the memory layouts that are read from or written by the kernel, BPF helpers, BPF loaders, libbpf, and BPF programs.
- `struct bpf_sock_ops` exposes live TCP/socket state and packet/header metadata. Misinterpreting callback-specific availability of `skb_data`, `skb_data_end`, or `skb_tcp_flags` can cause verifier rejection or incorrect TCP option behavior.
- `bpf_sock_ops_cb_flags` and `SK_BPF_CB_FLAGS` influence which future callbacks occur, so these constants shape event subscription state for TCP sockets.
- `struct bpf_fib_lookup` and `struct bpf_redir_neigh` are mutable helper argument blocks. Several fields are both inputs and outputs depending on flags and lookup result, including `family`, `ifindex`, destination address, source address, MTU, table ID, mark, VLAN tags, route metric, and MAC addresses.
- Opaque structs reserve map-value or object storage for kernel-managed state such as timers, dynamic pointers, work queues, BPF lists/rbtree nodes, refcounts, and spin locks. Their sizes and alignments are part of the UAPI contract.
- `struct bpf_line_info`, `struct bpf_func_info`, and `struct bpf_core_relo` carry BTF/debug/relocation metadata consumed during program load or introspection rather than packet-processing runtime.
- `struct bpf_insn_array_value` starts as a user-provided original instruction offset and is later adjusted by the verifier/loader to translated and JIT offsets, with deleted instructions represented by `(u32)-1`.

## Dependencies

- The chunk depends on integer and endian typedefs such as `__u8`, `__u16`, `__u32`, `__u64`, `__s32`, `__be16`, and `__be32`, plus `__bpf_md_ptr`, all defined earlier in or before this UAPI header.
- Several pointer fields reference BPF-visible structs defined elsewhere in this header or adjacent UAPI headers, including `struct bpf_sock`.
- Sock-ops comments reference helpers documented earlier in the same header, including `bpf_load_hdr_opt()`, `bpf_store_hdr_opt()`, `bpf_reserve_hdr_opt()`, `bpf_getsockopt()`, `bpf_setsockopt()`, and `bpf_sock_ops_cb_flags_set()`.
- Protocol constants mentioned by comments and field semantics come from networking UAPI headers, including `AF_INET`, `AF_INET6`, `IPPROTO_TCP`, `IPPROTO_UDP`, `ETH_P_*`, TCP flag values, and TCP socket option names such as `TCP_SAVE_SYN`.
- BTF and CO-RE records depend on LLVM emitting `__builtin_preserve_access_index()` relocation metadata, libbpf interpreting `.BTF` strings and relocation kinds, and the kernel exposing target BTF type IDs.
- The TCP state enum is expected to stay synchronized with kernel TCP states; the comments mention a build check in `net/ipv4/tcp.c`.

## Risks And Invariants

- This is UAPI: enum values, struct field order, field size, padding, union layout, and alignment are ABI-sensitive. Changing them can break compiled BPF programs, libbpf, bpftool, selftests, or userspace loaders.
- Comments repeatedly state extension rules: new sock-ops operator entries can only be added at the end, user-accessible SK_LOOKUP fields must be added at the end, and TCP state synchronization must be preserved.
- Several structs contain fields with callback- or flag-dependent meaning. For example, `struct bpf_fib_lookup::tot_len` and `mtu_result` share storage, `tos`, `flowinfo`, and `rt_metric` share storage, and `tbid` aliases VLAN output fields. Consumers must respect the helper call phase and flags.
- Opaque structs must retain their exact size and alignment even though their members are not semantically exposed. Shrinking, expanding, or changing alignment can break map value validation or generated `vmlinux.h` assumptions.
- `struct bpf_raw_tracepoint_args` uses a zero-length array extension for variadic raw tracepoint arguments. Toolchains or static analyzers that do not understand this kernel C pattern may report false positives.
- `BPF_SOCK_OPS_ALL_CB_FLAGS` must include every supported callback flag bit visible in the enum. Adding a new flag without updating the mask would make generic validation or set/get paths inconsistent.
- BPF CO-RE relocation kind numeric values are emitted by compilers and consumed by libbpf/kernel logic. Reordering or renumbering them would corrupt relocation interpretation.
- BTF formatting flag `BTF_F_PTR_RAW` exposes raw pointer formatting behavior; use policy is controlled by helpers, but the ABI flag itself is security-sensitive because it requests unobfuscated pointers.

## Unresolved Cross-Chunk References

- `struct bpf_sock_ops` starts before this requested range at line 6900; the earlier fields and the opening comments are needed for the full layout and byte-order contract.
- Helper documentation for sock ops, header options, perf event value reading, BTF printf, FIB lookup, MTU checks, timers, and kfuncs appears earlier in the same oversized header and is only referenced here by type/flag names.
- The kernel implementations that populate these contexts and consume these enums are outside this chunk, including TCP sock-ops dispatch, FIB/neighbor lookup helpers, flow dissector integration, sysctl/sockopt hooks, BTF/CO-RE relocation handling, timer helpers, kfunc implementations, and verifier/JIT instruction-array handling.
- The source of truth for matching TCP state numeric values is external to this header in kernel TCP implementation/build checks.
- The chunk closes the file include guard, so any preceding declarations, macros, and conditional compilation state from earlier chunks are part of the same public header contract even though they are not visible here.

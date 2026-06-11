## `sources/bpf-next/include/uapi/linux/bpf.h`

**Purpose:** This chunk defines UAPI-visible BPF data structures, enums, flags, and ABI contracts for socket operations, TCP state callbacks, device cgroup hooks, FIB lookup, flow dissector keys, BTF/CO-RE metadata, timers, dynptr/list/rbtree opaque types, and instruction-array map values. As a UAPI header, these layouts and numeric values are part of the userspace/kernel interface.

**Important symbols/configuration:**
- Sock ops fields visible here include TCP metrics, packet metadata pointers, `skb_len`, `skb_tcp_flags`, and `skb_hwtstamp`.
- `BPF_SOCK_OPS_*_CB_FLAG` controls which TCP sock_ops callbacks fire; `BPF_SOCK_OPS_ALL_CB_FLAGS = 0x7F`.
- `BPF_SOCK_OPS_*` enum lists callback operation IDs, including connection lifecycle, RTO/retransmit/state/RTT, TCP header option parsing/writing, and TX timestamping callbacks.
- `BPF_TCP_*` mirrors TCP states, with a visible comment that kernel TCP code build-checks this list.
- `TCP_BPF_*`, `SK_BPF_*`, `BPF_LOAD_HDR_OPT_TCP_SYN`, and `BPF_WRITE_HDR_*` define BPF sockopt/header-option control values.
- Network helper ABI includes `struct bpf_fib_lookup`, `struct bpf_redir_neigh`, `BPF_FIB_LOOKUP_*`, and FIB/MTU return enums.
- Metadata structs include `bpf_func_info`, `bpf_line_info`, `btf_ptr`, `bpf_core_relo`, and `bpf_insn_array_value`.
- Several opaque aligned structs expose verifier/runtime-managed storage: `bpf_timer`, `bpf_task_work`, `bpf_wq`, `bpf_dynptr`, `bpf_list_head`, `bpf_list_node`, `bpf_rb_root`, `bpf_rb_node`, `bpf_refcount`.

**Dependencies:** Uses Linux fixed-width UAPI types such as `__u32`, `__u64`, `__s32`, `__be16`, `__be32`, plus `__bpf_md_ptr(...)`. It references kernel/network concepts by ABI name only: TCP states, `AF_INET/AF_INET6`, `IPPROTO_TCP/UDP`, Ethernet MAC length assumptions, BTF, CO-RE, skb metadata, FIB rules, cgroups, tracepoints, probes, and sysctl.

**Integration role:** This is a central ABI declaration surface for eBPF programs and userspace tooling. BPF loaders, libbpf-style CO-RE relocation logic, generated `vmlinux.h`, verifier-facing map value layouts, and BPF C programs depend on these exact enum values, field order, field widths, alignment attributes, and “add new fields at the end” rules.

**Risks:**
- ABI stability is critical: reordering fields/enums or changing sizes/alignment can break compiled BPF objects and userspace loaders.
- Several enums state new entries must be appended; inserting values in the middle would corrupt callback or relocation semantics.
- Packed/aligned unions in `struct bpf_fib_lookup` are layout-sensitive.
- Opaque structs intentionally hide implementation; consumers must not assume internal meaning beyond size/alignment.
- Comments document helper availability and callback timing; misuse can occur if programs read `skb_data` in callbacks where it is unavailable.

**Study notes:**
- The sock_ops section is mostly a contract between callback reason codes, `args[]` meanings, and helper availability for TCP option parsing/writing.
- CO-RE relocation support is represented by `enum bpf_core_relo_kind` and `struct bpf_core_relo`; the access string encoding is part of the loader/kernel contract.
- BTF formatting uses `struct btf_ptr` plus `BTF_F_*` display flags.
- `struct bpf_insn_array_value` is notable for verifier-populated offsets after program load, including deleted-instruction handling via `(u32)-1`.
- Many comments are normative ABI documentation, not just explanatory notes; they should be preserved with any port or extraction.

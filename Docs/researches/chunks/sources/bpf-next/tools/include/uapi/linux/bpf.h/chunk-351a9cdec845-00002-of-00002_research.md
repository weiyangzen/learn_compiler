## `sources/bpf-next/tools/include/uapi/linux/bpf.h`

This chunk is a UAPI-facing BPF header fragment defining kernel/user-visible data layouts, flags, callback operation IDs, and ABI structs used by BPF programs, libbpf/tooling, verifier metadata, and network/kernel integration points. It begins mid-`sock_ops` context structure and ends at the file guard close.

Important symbols and configuration include:

- `BPF_SOCK_OPS_*_CB_FLAG`: callback subscription flags for TCP sock ops events, including retransmit, state, RTT, TCP header option parsing/writing, and timestamping-related behavior.
- `BPF_SOCK_OPS_ALL_CB_FLAGS = 0x7F`: mask of supported sock ops callback flags.
- `SK_BPF_CB_TX_TIMESTAMPING` / `SK_BPF_CB_MASK`: socket BPF callback feature flagging for timestamping.
- `BPF_SOCK_OPS_*` enum: ordered sock ops operation IDs. Comments explicitly say new entries can only be appended.
- `BPF_TCP_*` enum: BPF-visible TCP states, with a noted build check against TCP state definitions.
- `TCP_BPF_*` options: BPF-specific TCP sockopt option numbers for initial window, congestion clamp, delayed ACK/RTO settings, SYN extraction, sock ops flags, and socket memory bypass.
- Network helper ABI structs: `bpf_fib_lookup`, `bpf_redir_neigh`, `bpf_flow_keys`.
- Trace/debug/BTF/CO-RE structs: `bpf_raw_tracepoint_args`, `bpf_func_info`, `bpf_line_info`, `btf_ptr`, `bpf_core_relo`.
- Opaque runtime objects: `bpf_timer`, `bpf_dynptr`, `bpf_list_head`, `bpf_rb_root`, `bpf_refcount`, etc., with explicit alignment.
- Program context structs: `bpf_cgroup_dev_ctx`, `bpf_sysctl`, `bpf_sockopt`, `bpf_sk_lookup`.
- Binary tooling metadata: `bpf_insn_array_value`, used by `BPF_MAP_TYPE_INSN_ARRAY` entries to map original, translated, and JIT instruction offsets.

Visible dependencies are mostly fixed-width kernel UAPI types and attributes: `__u32`, `__u64`, `__s32`, `__u8`, `__u16`, `__be16`, `__be32`, `__attribute__((packed, aligned(...)))`, and `__bpf_md_ptr(...)`. Several layouts depend on network byte order conventions and externally defined constants such as address families, IP protocols, Ethernet protocol IDs, and TCP flags.

The integration role is ABI-critical. These definitions are shared between BPF programs, user-space loaders/tooling, and kernel verifier/runtime code. The sock ops definitions connect BPF programs to TCP lifecycle events and packet/header-option manipulation. FIB, MTU, flow dissector, device cgroup, sysctl, sockopt, and SK lookup structs define context or helper I/O formats. CO-RE relocation structs describe how compiler-emitted BTF relocation data is passed through libbpf and into the kernel.

Risks and constraints:

- Enum order is ABI-sensitive; comments explicitly require appending new sock ops entries only at the end.
- Struct layout, padding, packing, alignment, and field ordering are UAPI contracts. Changing them can break compiled BPF programs or user-space loaders.
- TCP state values must stay synchronized with kernel TCP definitions; the comment notes a build check elsewhere.
- `bpf_fib_lookup` uses unions for input/output fields, so callers must understand which fields are valid before and after helper calls.
- Opaque structs intentionally expose size/alignment without internals; changing their storage shape is ABI-relevant.
- CO-RE relocation fields and `bpf_core_relo_kind` values must remain compatible with LLVM/libbpf expectations.
- Header-option callbacks rely on contextual availability of `skb_data`, `skb_data_end`, `skb_tcp_flags`, and helper behavior; misuse can produce verifier failures or incorrect packet handling.

Study notes:

- Treat this file as a contract, not just declarations.
- Pay attention to comments describing when fields are valid, especially in sock ops TCP header option callbacks.
- For networking helpers, distinguish host byte order from network byte order fields.
- For CO-RE, study `bpf_core_relo_kind` together with `struct bpf_core_relo`; the comments explain how field/type/enum relocations are encoded.
- For binary tooling, `bpf_insn_array_value` is relevant to instruction offset tracking across verifier translation and JIT output.

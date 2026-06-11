## `sources/bpftool/include/uapi/linux/bpf.h`

This chunk is the tail of the Linux BPF UAPI header vendored under `bpftool`. It defines ABI-facing constants, enums, and structs used by user space and BPF programs to agree with kernel BPF behavior. The visible content is mostly networking, sock ops, FIB lookup, BTF/CO-RE metadata, and opaque runtime object layouts.

Important symbols include:

- `BPF_SOCK_OPS_*_CB_FLAG` and `BPF_SOCK_OPS_ALL_CB_FLAGS`: callback subscription flags for TCP sock ops programs.
- `BPF_SOCK_OPS_*`: sock ops callback operation IDs. Comments document when each callback fires and what `args[]`, `skb_data`, and `skb_tcp_flags` mean.
- `BPF_TCP_*`: BPF-visible TCP state constants, intended to stay aligned with kernel TCP states.
- `TCP_BPF_*`, `SK_BPF_*`: socket option names for BPF-specific TCP/socket behavior.
- `struct bpf_fib_lookup`, `struct bpf_redir_neigh`: input/output ABI for FIB and neighbor lookup helpers.
- `struct bpf_flow_keys`: flow dissector output/input layout.
- `struct bpf_func_info`, `struct bpf_line_info`: BPF debug/metadata records.
- Opaque aligned structs such as `bpf_timer`, `bpf_dynptr`, `bpf_wq`, `bpf_list_head`, `bpf_rb_node`: fixed ABI shells for kernel-managed BPF objects.
- `struct bpf_sockopt`, `struct bpf_sk_lookup`, `struct btf_ptr`: program context or helper argument layouts.
- `enum bpf_core_relo_kind` and `struct bpf_core_relo`: CO-RE relocation ABI emitted by LLVM, consumed by libbpf, and passed toward the kernel.
- `struct bpf_insn_array_value`: entry type for `BPF_MAP_TYPE_INSN_ARRAY`.

Dependencies are UAPI integer/endian types such as `__u32`, `__u64`, `__be16`, `__be32`, plus BPF metadata pointer annotation `__bpf_md_ptr`. The comments also reference helper APIs like `bpf_load_hdr_opt()`, `bpf_store_hdr_opt()`, `bpf_reserve_hdr_opt()`, `bpf_getsockopt()`, `bpf_setsockopt()`, `bpf_fib_lookup()`, and `bpf_snprintf_btf()`, but their implementations are not present in this chunk.

Its integration role is ABI definition rather than executable logic. `bpftool` and related BPF user-space tooling need this header to compile against kernel BPF constants and struct layouts, especially for program loading, BTF/CO-RE handling, map value interpretation, and networking helper interfaces.

Key risks are ABI drift and layout sensitivity. Several comments explicitly require append-only enum growth or kernel alignment checks. Packed/aligned unions in `struct bpf_fib_lookup` and opaque aligned structs must not be casually changed. The chunk begins mid-comment/mid-struct, so any analysis of the preceding containing struct is incomplete from this prompt alone.

Study notes: treat this as a contract file. The comments are unusually important because they describe callback timing, valid fields per callback, argument meanings, and helper expectations. For compiler/tooling study, the CO-RE section is especially relevant: `bpf_core_relo_kind` and `struct bpf_core_relo` define how Clang-emitted relocation metadata is represented for libbpf/kernel consumption.

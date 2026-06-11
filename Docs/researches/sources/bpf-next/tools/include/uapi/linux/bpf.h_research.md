# Research: sources/bpf-next/tools/include/uapi/linux/bpf.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/include/uapi/linux/bpf.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/include/uapi/linux/bpf.h/chunk-351a9cdec845-00001-of-00002_research.md` |
| 2 | 262144-285904 | `Docs/researches/chunks/sources/bpf-next/tools/include/uapi/linux/bpf.h/chunk-351a9cdec845-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-351a9cdec845-00001-of-00002`

## `sources/bpf-next/tools/include/uapi/linux/bpf.h`

**Purpose:**  
This is a UAPI header defining the userspace-visible eBPF ABI: instruction encodings, syscall command IDs, map/program/link/attach types, `union bpf_attr` syscall layouts, helper IDs, helper flags, and public context/info structs used by BPF loaders, tools, tests, and generated bindings.

**Important symbols and configuration:**  
- Instruction ABI: `struct bpf_insn`, `BPF_REG_*`, `BPF_ALU64`, `BPF_JMP32`, atomic ops, pseudo source registers such as `BPF_PSEUDO_MAP_FD`, `BPF_PSEUDO_FUNC`, `BPF_PSEUDO_KFUNC_CALL`.
- Syscall ABI: `enum bpf_cmd` plus `union bpf_attr`, including layouts for `BPF_MAP_CREATE`, `BPF_PROG_LOAD`, object pin/get, attach/query, BTF load, batch map ops, link create/update, token create, stream read, and struct_ops association.
- Object type enums: `bpf_map_type`, `bpf_prog_type`, `bpf_attach_type`, `bpf_link_type`, `bpf_perf_event_type`.
- Helper ABI: `___BPF_FUNC_MAPPER` assigns stable integer IDs to helpers; `enum bpf_func_id` derives `BPF_FUNC_*` constants from it. The chunk explicitly notes this helper list is effectively frozen and new functionality should prefer kfuncs.
- Public context/data structs: `__sk_buff`, `xdp_md`, `bpf_sock`, `bpf_tcp_sock`, `bpf_sock_tuple`, `sk_msg_md`, `sk_reuseport_md`, `bpf_prog_info`, `bpf_map_info`, `bpf_btf_info`, `bpf_link_info`, `bpf_token_info`, `bpf_sock_addr`, and partial `bpf_sock_ops`.
- ABI size/alignment details are deliberate: many structs use `__aligned_u64`, explicit padding fields, flexible arrays, bitfields, and `__attribute__((aligned(8)))`.

**Dependencies:**  
- Includes `<linux/types.h>` and `<linux/bpf_common.h>`.
- Uses Linux UAPI integer types such as `__u32`, `__u64`, `__s32`, `__be16`, `__be32`, and `__aligned_u64`.
- The large helper documentation refers to kernel facilities and config options such as `CONFIG_CGROUP_BPF`, `CONFIG_BPF_LIRC_MODE2`, `CONFIG_NET`, `CONFIG_XFRM`, `CONFIG_SOCK_CGROUP_DATA`, and BTF support.

**Integration role:**  
This file is the contract between userspace BPF tooling and the kernel BPF subsystem. Loaders populate `union bpf_attr` for `bpf()` syscalls, compilers/assemblers rely on opcode and helper IDs, and introspection tools consume info structs. Because this copy lives under `tools/include/uapi`, it is likely used by kernel-side tools/selftests rather than by the running system headers.

**Risks:**  
- Numeric enum values and struct layouts are ABI-sensitive; reordering or inserting fields anywhere except documented append-only positions can break userspace or generated bindings.
- `union bpf_attr` overlays many command-specific layouts, so padding, alignment, and field reuse are easy sources of subtle syscall bugs.
- Some definitions are deprecated but retained for compatibility, such as `bpf_lpm_trie_key`, cgroup storage map aliases, and old timestamp names.
- Helper documentation includes behavior/security warnings: `bpf_probe_write_user`, `bpf_trace_printk`, kallsyms lookup, timers, kptr exchange, dynptr invalidation, and direct packet access helpers all have verifier or runtime constraints.
- This chunk ends mid-definition of `struct bpf_sock_ops`; any analysis of that struct is incomplete.

**Study notes:**  
Start with the ABI layers in order: instruction encoding, syscall commands plus `union bpf_attr`, map/program/link type enums, helper IDs, then context structs. Pay special attention to comments saying fields may only be appended, because those identify stable ABI surfaces. For compiler or binary-tooling work, the most relevant pieces are `struct bpf_insn`, pseudo instruction constants, `BPF_FUNC_*` numeric IDs, and the syscall attribute layouts used by loaders.

### Chunk 2: `chunk-351a9cdec845-00002-of-00002`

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

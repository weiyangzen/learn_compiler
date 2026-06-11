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

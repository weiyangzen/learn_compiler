## `sources/bpf-next/include/uapi/linux/bpf.h`

**Purpose:** UAPI header defining the user/kernel ABI for eBPF: instruction encodings, syscall command IDs, map/program/link/attach types, `union bpf_attr` layouts for `bpf()` commands, helper function IDs, helper flags, and user-visible context/info structs. This chunk is a partial view and ends mid-definition of `struct bpf_sock_ops`.

**Important symbols/configuration:**
- Instruction ABI: `struct bpf_insn`, register enum `BPF_REG_0..BPF_REG_10`, opcode extensions such as `BPF_ALU64`, `BPF_JMP32`, `BPF_DW`, `BPF_ATOMIC`, `BPF_CALL`, `BPF_EXIT`, pseudo sources like `BPF_PSEUDO_MAP_FD`, `BPF_PSEUDO_CALL`, `BPF_PSEUDO_KFUNC_CALL`.
- Syscall ABI: `enum bpf_cmd` includes map/program/link/BTF/token operations such as `BPF_MAP_CREATE`, `BPF_PROG_LOAD`, `BPF_LINK_CREATE`, `BPF_TOKEN_CREATE`, `BPF_PROG_STREAM_READ_BY_FD`, `BPF_PROG_ASSOC_STRUCT_OPS`.
- Object taxonomies: `enum bpf_map_type`, `enum bpf_prog_type`, `enum bpf_attach_type`, `enum bpf_link_type`, `enum bpf_perf_event_type`.
- Central ABI payload: `union bpf_attr` with command-specific structs for map create/update/batch, program load, object pin/get, attach/detach/query, test run, BTF load, link create/update, tokens, streams, and struct_ops association. It is explicitly `aligned(8)`.
- Helper ABI: `___BPF_FUNC_MAPPER` assigns stable numeric IDs for helpers `BPF_FUNC_*` from `map_lookup_elem = 1` through `cgrp_storage_delete = 211`; comments state this helper list is effectively frozen and new functionality should prefer kfuncs.
- Context/data structs: `__sk_buff`, `xdp_md`, `bpf_sock`, `bpf_tcp_sock`, `bpf_sock_tuple`, `sk_msg_md`, `sk_reuseport_md`, `bpf_prog_info`, `bpf_map_info`, `bpf_btf_info`, `bpf_link_info`, `bpf_token_info`, `bpf_sock_addr`, and partial `bpf_sock_ops`.
- ABI constants and flags cover verifier/program load behavior, map creation/access, attach ordering, ring buffers, dynptrs, skb/XDP helpers, checksum updates, redirects, local storage, stack collection, timers, BTF formatting, and socket lookup/assignment.

**Dependencies:** Includes `<linux/types.h>` and `<linux/bpf_common.h>`. The file relies on UAPI integer and endian typedefs such as `__u32`, `__u64`, `__s32`, `__be16`, `__be32`, and `__aligned_u64`. Comments reference many kernel subsystems and configs, including cgroups, XDP, TC, BTF, perf events, TraceFS, LIRC, XFRM, IMA, networking, and user namespaces.

**Integration role:** This header is the contract consumed by userspace loaders, libbpf-like tooling, BPF compilers/assemblers, test harnesses, and kernel syscall handlers. Numeric enum values, struct layout, field order, alignment, and flag bit positions are ABI-sensitive. The helper documentation block is also machine-parsable by `scripts/bpf_doc.py` to generate manual pages.

**Risks:**
- Do not reorder enum entries, helper IDs, fields, or union layouts; many values are stable ABI and encoded into binaries or syscall payloads.
- Several structs explicitly say new fields must only be added at the end; inserting fields would break userspace/kernel layout compatibility.
- Bitfields and anonymous unions in UAPI structs require careful compiler/layout compatibility.
- Some helpers invalidate packet pointers after modifying skb/XDP buffers; verifier users must revalidate direct packet access.
- Many helpers are gated by program type, attach type, kernel config, capabilities, or sleepable context; misuse yields verifier rejection or runtime errors.
- Deprecated aliases remain ABI-relevant, e.g. cgroup storage map types and old skb timestamp names.
- Partial chunk ends before completing `struct bpf_sock_ops`, so notes should not assume its final fields or closing layout.

**Study notes:** Treat this file as an ABI map, not ordinary implementation. For compiler work, focus on `struct bpf_insn`, opcode constants, register numbering, pseudo instruction conventions, helper call IDs, and return-code enums. For loader/syscall work, focus on `union bpf_attr`, object type enums, flags, and info structs. For documentation tooling, the long helper comment block is structured source data, not just prose.

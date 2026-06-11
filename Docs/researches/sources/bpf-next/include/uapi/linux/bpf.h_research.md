# Research: sources/bpf-next/include/uapi/linux/bpf.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/include/uapi/linux/bpf.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/include/uapi/linux/bpf.h/chunk-e342dd08698c-00001-of-00002_research.md` |
| 2 | 262144-285905 | `Docs/researches/chunks/sources/bpf-next/include/uapi/linux/bpf.h/chunk-e342dd08698c-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e342dd08698c-00001-of-00002`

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

### Chunk 2: `chunk-e342dd08698c-00002-of-00002`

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

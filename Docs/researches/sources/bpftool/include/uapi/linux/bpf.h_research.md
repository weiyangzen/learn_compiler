# Research: sources/bpftool/include/uapi/linux/bpf.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpftool/include/uapi/linux/bpf.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpftool/include/uapi/linux/bpf.h/chunk-b6d520b9c28c-00001-of-00002_research.md` |
| 2 | 262144-285719 | `Docs/researches/chunks/sources/bpftool/include/uapi/linux/bpf.h/chunk-b6d520b9c28c-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b6d520b9c28c-00001-of-00002`

## `sources/bpftool/include/uapi/linux/bpf.h`

This chunk is the start of the Linux UAPI eBPF header vendored under `bpftool`. It defines the user/kernel ABI for eBPF bytecode, `bpf()` syscall commands, map/program/link types, syscall attribute layout, helper IDs, helper flags, and many user-visible context/info structures. The visible file is ABI-heavy: field order, enum numeric order, alignment, and “append-only” struct comments are part of compatibility.

Important symbols and configuration:

- Includes `<linux/types.h>` and `<linux/bpf_common.h>` for fixed-width UAPI types such as `__u32`, `__u64`, `__aligned_u64`, `__be16`, and common BPF opcode definitions.
- Instruction encoding constants extend classic BPF: `BPF_JMP32`, `BPF_ALU64`, `BPF_DW`, `BPF_MEMSX`, `BPF_ATOMIC`, endian conversion flags, signed/unsigned jump opcodes, call/exit opcodes, and atomic operation immediates.
- `struct bpf_insn` is the core 8-byte eBPF instruction layout: `code`, 4-bit destination/source registers, signed offset, and signed immediate.
- Register ABI is fixed by `BPF_REG_0` through `BPF_REG_10`, with `MAX_BPF_REG`.
- `enum bpf_cmd` defines syscall command numbers in declaration order, including map, program, BTF, link, iterator, token, stream-read, and struct_ops association commands.
- `enum bpf_map_type`, `enum bpf_prog_type`, `enum bpf_attach_type`, and `enum bpf_link_type` define ABI-visible type IDs. Several entries are explicitly deprecated aliases, for example `BPF_MAP_TYPE_CGROUP_STORAGE`.
- `union bpf_attr` is the main syscall argument ABI. It contains command-specific layouts for map creation, element operations, batch operations, program loading, object pin/get, attach/detach, test-run, ID lookup, info query, raw tracepoints, BTF load, link create/update/detach, iterators, token creation, stream read, and struct_ops association. It is explicitly `aligned(8)`.
- `BPF_OBJ_NAME_LEN`, `BPF_BUILD_ID_SIZE`, `BPF_TAG_SIZE`, stream IDs, stats types, and stack build-id structures provide shared sizing constants used by tooling.
- The large helper documentation block is source-of-truth-style text for helper manuals and is consumed by scripts such as `scripts/bpf_doc.py`.
- `___BPF_FUNC_MAPPER` assigns stable numeric IDs to BPF helpers. `enum bpf_func_id` is generated from it, and comments state the helper list is effectively frozen; new functionality should prefer kfuncs.
- Helper flags are grouped after helper IDs: checksum, tunnel, stack, perf event, ring buffer, skb adjust-room, redirect, storage, branch records, `sk_assign`, timestamp, and other helper-specific flags.
- User-visible BPF context structs are defined for packet/socket hooks and object introspection: `__sk_buff`, `xdp_md`, `sk_msg_md`, `sk_reuseport_md`, `bpf_sock_addr`, `bpf_sock_ops` begins in this chunk, plus `bpf_prog_info`, `bpf_map_info`, `bpf_btf_info`, `bpf_link_info`, and `bpf_token_info`.

Dependencies and integration role:

- This header is consumed by bpftool and other userspace code that needs kernel BPF ABI definitions without depending directly on the host system header version.
- It also serves generated/documentation workflows through its structured helper comments and mapper macros.
- `bpftool` likely relies on the enums and info structs to decode kernel object metadata, construct `bpf_attr` syscall payloads, and render program/map/link types. The prompt only shows the header, so specific call sites are not visible here.

Risks and compatibility notes:

- Numeric enum order is ABI. Reordering `bpf_cmd`, helper IDs, map types, program types, attach types, or link types would break userspace/kernel interpretation.
- `union bpf_attr` layout is syscall ABI. Field insertion, type-size changes, alignment changes, or moving members would be high risk.
- Many structs state that new fields can only be added to the end. Existing field offsets are part of the contract used by BPF verifier/context access and userspace introspection.
- Several fields encode pointers as `__aligned_u64`; userspace must populate them carefully for 32-bit/64-bit compatibility.
- Endianness is explicit in several packet/socket fields, for example IPv4/IPv6 addresses and ports stored in network byte order versus host byte order.
- Some helper docs call out verifier invalidation after helpers mutate packet buffers. BPF programs using direct packet access must revalidate pointers after such calls.
- Some helpers are restricted by kernel config, program type, privileges, sleepable context, or hook type. Tooling should not assume availability from this header alone.
- The self-referential-looking `#define BPF_F_LINK BPF_F_LINK /* 1 << 13 */` is intentional compatibility machinery around the later flag definition and should not be “cleaned up” casually.

Study notes:

- Treat this file as ABI definition, not ordinary internal C. Stability and exact layout matter more than local style cleanup.
- The most important reading path is: instruction encoding and registers, then `enum bpf_cmd`, then `union bpf_attr`, then helper ID mapping and helper flags, then context/info structs.
- For bpftool research, focus on where the tool maps these enum values to strings and where it fills or reads `bpf_attr`, `bpf_prog_info`, `bpf_map_info`, and `bpf_link_info`.
- This is chunk 1 of 2 and ends partway through `struct bpf_sock_ops`; conclusions about the remainder of that struct or later definitions should wait for the next chunk.

### Chunk 2: `chunk-b6d520b9c28c-00002-of-00002`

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

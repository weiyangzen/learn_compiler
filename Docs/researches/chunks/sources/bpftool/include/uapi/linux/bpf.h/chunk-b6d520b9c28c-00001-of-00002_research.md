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

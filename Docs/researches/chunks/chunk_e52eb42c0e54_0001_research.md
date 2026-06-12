# Chunk Research: chunk_e52eb42c0e54_0001

Source path: `sources/linux/include/uapi/linux/bpf.h`
Line range: 1-6944

## Scope

This chunk covers the first 6,944 lines of the Linux UAPI BPF header. It defines public constants, instruction encoding pieces, syscall command IDs, map/program/attach/link type enums, `union bpf_attr`, the generated BPF helper ID surface, helper flag constants, and the beginning of user-visible BPF context/data structures. The chunk ends inside `struct bpf_sock_ops`, so that structure and later socket operation constants are incomplete here.

## APIs And ABI Surface

- Header guard and dependencies: `_UAPI__LINUX_BPF_H__` wraps the file, with type dependencies from `<linux/types.h>` and classic BPF opcode dependencies from `<linux/bpf_common.h>`.
- Instruction encoding API: lines 14-80 add extended eBPF opcode classes and fields (`BPF_JMP32`, `BPF_ALU64`, `BPF_DW`, `BPF_MEMSX`, `BPF_ATOMIC`, endian conversion, signed/unsigned jump encodings, `BPF_CALL`, `BPF_EXIT`), atomic operation immediates (`BPF_FETCH`, `BPF_XCHG`, `BPF_CMPXCHG`, acquire/release markers), register IDs `BPF_REG_0` through `BPF_REG_10`, and `struct bpf_insn`.
- Map key and iterator ABI: `struct bpf_lpm_trie_key`, `struct bpf_lpm_trie_key_hdr`, `struct bpf_lpm_trie_key_u8`, `struct bpf_cgroup_storage_key`, `enum bpf_cgroup_iter_order`, and `union bpf_iter_link_info` expose LPM trie keys, cgroup-storage keys, and iterator link creation parameters.
- BPF syscall command API: lines 156-955 document commands such as map create/update/delete/batch operations, program load/test/query, object pin/get, attach/detach, BTF load/get, link create/update/detach, iterator creation, token creation, stream read, and struct_ops association. `enum bpf_cmd` then assigns stable command numbers through `__MAX_BPF_CMD`.
- Type enums: the chunk exports `enum bpf_map_type`, `enum bpf_prog_type`, `enum bpf_attach_type`, `enum bpf_link_type`, and `enum bpf_perf_event_type`. These enum values are ABI-relevant because user space and kernel dispatch tables interpret their numeric values.
- Attach/load/map flags: cgroup attach flags (`BPF_F_ALLOW_OVERRIDE`, `BPF_F_ALLOW_MULTI`, `BPF_F_REPLACE`, ordering and ID flags), `BPF_PROG_LOAD` flags (`BPF_F_STRICT_ALIGNMENT`, `BPF_F_ANY_ALIGNMENT`, test flags, sleepable, XDP-frags, device-bound, token FD), map creation flags (`BPF_F_NO_PREALLOC`, `BPF_F_MMAPABLE`, `BPF_F_INNER_MAP`, arena/ringbuf/token/hash-related flags), query/test-run flags, and kprobe/uprobe/netfilter link flags.
- Pseudo instruction constants: `BPF_PSEUDO_MAP_FD`, `BPF_PSEUDO_MAP_IDX`, `BPF_PSEUDO_MAP_VALUE`, `BPF_PSEUDO_MAP_IDX_VALUE`, `BPF_PSEUDO_BTF_ID`, `BPF_PSEUDO_FUNC`, `BPF_PSEUDO_CALL`, and `BPF_PSEUDO_KFUNC_CALL` define verifier/JIT interpretation of `ldimm64` and call instruction fields.
- `union bpf_attr`: line 1510 starts the central syscall argument ABI. It contains command-specific layouts for map creation, element operations, batch operations, program load, object pin/get, program attach/detach, test run, ID iteration/get-by-ID, info lookup, query, raw tracepoint open, BTF load, task FD query, link create/update/detach, stats, iterator creation, map binding, token creation, program stream read, and struct_ops association. The union is explicitly `aligned(8)`.
- Helper documentation and helper IDs: lines 1927-5903 contain parsable RST-style helper documentation consumed by `scripts/bpf_doc.py`. Lines 5904-6136 define `___BPF_FUNC_MAPPER`, compatibility macro `__BPF_FUNC_MAPPER`, and `enum bpf_func_id`. The mapper currently names 212 helper entries from `unspec` value 0 through `cgrp_storage_delete` value 211 and notes that the helper list is effectively frozen in favor of kfuncs.
- Helper flags: lines 6138-6313 define flags and mode enums used by helpers for checksum updates, tunnel keys, stack collection, perf/ringbuf output, csum levels, skb room adjustment, local storage creation, branch records, ringbuf query bits, `sk_assign`, `bpf_bprm_opts_set`, and redirect behavior.
- Metadata pointer ABI: `__bpf_md_ptr(type, name)` wraps verifier-visible metadata pointers in an 8-byte aligned union with a 64-bit anonymous bitfield, preserving 64-bit slot layout even when user-space compilation uses different pointer widths.
- Program context and return-code structs/enums in this chunk: `struct __sk_buff`, `struct bpf_tunnel_key`, `struct bpf_xfrm_state`, `enum bpf_ret_code`, `struct bpf_sock`, `struct bpf_tcp_sock`, `struct bpf_sock_tuple`, `enum tcx_action_base`, `struct bpf_xdp_sock`, `enum xdp_action`, `struct xdp_md`, `struct bpf_devmap_val`, `struct bpf_cpumap_val`, `enum sk_action`, `struct sk_msg_md`, `struct sk_reuseport_md`, `struct bpf_prog_info`, `struct bpf_map_info`, `struct bpf_btf_info`, `struct bpf_link_info`, `struct bpf_token_info`, `struct bpf_sock_addr`, and the first part of `struct bpf_sock_ops`.

## Control Flow And Data Flow

- This is a declarative UAPI header, so there is no executable control flow. Its control behavior is indirect: numeric constants and tagged union layouts drive kernel-side dispatch in the `bpf()` syscall, verifier behavior, JIT code generation, attach/link management, and user-space introspection.
- Syscall flow is encoded as `enum bpf_cmd` plus matching `union bpf_attr` members. User space sets `cmd`, fills the corresponding `bpf_attr` variant, and the kernel interprets only the fields valid for that command. Some variants intentionally share storage through anonymous unions, such as `target_fd`/`target_ifindex`, `attach_prog_fd`/`attach_btf_obj_fd`, and `relative_fd`/`relative_id`.
- Link-creation flow is particularly multiplexed. `bpf_attr.link_create` contains common `prog_fd`/`map_fd`, target, attach type, and flags, followed by an attach-type-specific union for BTF targets, iterators, perf-event cookies, kprobe/uprobe multi arrays, tracing cookies, netfilter hook data, tcx/netkit/cgroup relative ordering, and related revision checks.
- Helper-call flow is encoded through `BPF_CALL` instruction immediates. `___BPF_FUNC_MAPPER` is the single source in this chunk that maps helper names to stable integer IDs, and `enum bpf_func_id` is generated from it.
- Documentation flow is source-to-manpage: the helper comment block is formatted for `scripts/bpf_doc.py`, then `rst2man`. The comment explicitly preserves some trailing whitespace for RST paragraph behavior, so formatting-only edits can change generated documentation.
- Program-context flow is verifier-mediated. Structs such as `__sk_buff`, `xdp_md`, `sk_msg_md`, `sk_reuseport_md`, `bpf_sock_addr`, and `bpf_sock_ops` expose read/write fields according to program type and attach type. Comments in the structs record byte order and access restrictions that verifier and kernel context-conversion code must honor.

## State And Invariants

- ABI stability is the primary invariant. Enum numeric order, struct field order, field sizes, alignment attributes, and anonymous union overlays are externally visible to user space.
- Several structs state that new fields can only be appended: `__sk_buff`, `bpf_xfrm_state`, `xdp_md`, `bpf_devmap_val`, `bpf_cpumap_val`, `sk_msg_md`, and `bpf_sock_ops` comments all encode append-only expectations. Changing existing fields would break CO-RE, libbpf, loaders, and compiled BPF programs.
- `union bpf_attr` is versioned by size passed to the syscall; adding fields at the end of existing command structs or into reserved/padded locations is less risky than reordering. The `aligned(8)` attribute and `__aligned_u64` pointers are part of 32-bit/64-bit user-space compatibility.
- Helper IDs are stable. The chunk explicitly warns that the helper list is effectively frozen; new functionality should generally use kfuncs, which have weaker stability guarantees.
- Many flags share bit positions in command-specific namespaces. For example `BPF_F_REPLACE` and map `BPF_F_LINK` are not globally interchangeable despite using the same prefix pattern. Consumers must interpret flags in the context of the command/helper field that carries them.
- Network byte order is repeatedly part of the ABI for socket and packet metadata fields (`remote_ip4`, `remote_ip6`, `remote_port`, `tunnel_flags`, `dst_port`, etc.), while some local fields are host order (`local_port`, `src_port`). Misinterpreting byte order changes program behavior without compiler errors.

## Dependencies

- Type dependencies come from Linux UAPI scalar and endian types such as `__u8`, `__u16`, `__u32`, `__u64`, `__s16`, `__s32`, `__be16`, `__be32`, and `__aligned_u64`.
- Classic BPF constants in `<linux/bpf_common.h>` provide baseline instruction encoding pieces extended by this header.
- Kernel implementation dependencies are not included here but are implied by enum and struct comments: syscall dispatch for `bpf_cmd`, verifier handling for instruction encodings and pseudo sources, BPF map implementations, program-type attach logic, BTF, bpf_link, perf events, cgroups, netfilter, XDP, TC/TCX, netkit, sockmap, ringbuf/user-ringbuf, local storage, arena, and struct_ops.
- Tooling dependencies include `scripts/bpf_doc.py` and `rst2man` for helper manual generation, `bpf_types.h` for keeping `bpf_link_type_strs[]` synchronized with `enum bpf_link_type`, and userspace libraries such as libbpf that consume the UAPI.
- Some comments reference external kernel documentation or sample helpers, including `Documentation/bpf/kfuncs.rst` and endian helpers in `samples/bpf/bpf_endian.h`.

## Risks

- ABI break risk is high for any edit that renumbers enums, changes struct layout, removes anonymous padding, changes `__aligned_u64` usage, or moves fields inside `union bpf_attr`.
- Parser/generator risk exists in helper documentation. The large helper comment block has RST-sensitive formatting and intentional trailing whitespace; automated cleanup tools can break generated manpages.
- Macro expansion risk exists around `___BPF_FUNC_MAPPER`. The mapper is variadic and supports old callers through `__BPF_FUNC_MAPPER`; changing its signature or line-continuation backslashes can break in-tree and out-of-tree users.
- Semantic flag collisions are easy because many flags have identical names or bit positions but different command/helper namespaces. Documentation or binding generators need to preserve namespace context.
- Partial-struct risk at this chunk boundary: `struct bpf_sock_ops` is open at line 6944 and continues in the next chunk. Any analysis of its full ABI, append-only boundary, callback flags, or operation codes must include later lines.
- Endianness and access-width comments are part of the usable contract for BPF context fields. Bindings that flatten these structs without carrying byte-order/access semantics can produce subtly wrong BPF programs.
- Tracing program stability is explicitly weaker than other UAPI surfaces because tracing program contexts can depend on kernel internals. This chunk documents that tracing program types are not stable across kernel releases.

## Unresolved Cross-Chunk References

- `struct bpf_sock_ops` continues after line 6944. Later fields, callback flags, sock_ops operation enums, TCP state enums, FIB lookup structs, CO-RE relocation structs, iterator state, kfunc flags, and final header closure are outside this chunk.
- The chunk references callback flags in `uapi/linux/tcp.h`, but the actual flag definitions are not visible here.
- `bpf_link_type_strs[]` synchronization in `bpf_types.h` is referenced but not present in this chunk.
- Kernel-side implementations for all commands, helpers, verifier logic, attach logic, and map/program/link object lifetimes are outside this UAPI header.
- Full validation of helper documentation completeness requires comparing the comment block against `___BPF_FUNC_MAPPER` and kernel helper implementations; only the local mapper/documentation relationship is visible in this chunk.

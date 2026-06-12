# Chunk Research: chunk_7d68fff040b1_0001

Source path: `sources/linux/tools/include/uapi/linux/bpf.h`
Line range: 1-6944

## Scope

This chunk is the opening and dominant portion of the Linux UAPI eBPF header. It starts with the syscall-note GPL license, include guard, and dependencies on `linux/types.h` and `linux/bpf_common.h`, then defines the public userspace/kernel ABI for BPF instruction encoding, syscall commands, map/program/link/attach types, command attributes, helper IDs, helper flags, and many verifier-visible context structures.

The range is declarative C UAPI content: macros, enums, structs, unions, and documentation comments. It contains no function bodies, but it defines the constants and layouts that drive the `bpf()` syscall ABI, eBPF bytecode interpretation, verifier-visible program metadata, and helper call numbering. The chunk ends inside `struct bpf_sock_ops` at a comment beginning the packet-data fields, so both that structure and later sock-ops definitions continue outside this requested range.

## APIs And Data Defined

- Instruction encoding macros extend classic BPF with eBPF classes and operations: `BPF_JMP32`, `BPF_ALU64`, `BPF_DW`, `BPF_MEMSX`, `BPF_ATOMIC`, endian conversion flags, jump encodings, call/exit encodings, and atomic immediate encodings such as `BPF_FETCH`, `BPF_XCHG`, `BPF_CMPXCHG`, `BPF_LOAD_ACQ`, and `BPF_STORE_REL`.
- Register and instruction ABI is defined by the `BPF_REG_0` through `BPF_REG_10` enum, `MAX_BPF_REG`, and `struct bpf_insn` with opcode, 4-bit destination/source registers, signed offset, and signed immediate.
- Map/key support structures include deprecated and replacement LPM trie key layouts, `struct bpf_cgroup_storage_key`, cgroup iterator ordering, and `union bpf_iter_link_info` for map, cgroup, and task iterator link creation details.
- The large syscall command documentation block describes `BPF_MAP_CREATE`, element operations, program load/test/query operations, object pin/get/info operations, BTF operations, batch map operations, link operations, stats, iterator creation, tokens, program stream read, and struct-ops association.
- `enum bpf_cmd` provides the command selector for `bpf()` through `BPF_PROG_ASSOC_STRUCT_OPS`, with compatibility alias `BPF_PROG_RUN = BPF_PROG_TEST_RUN`.
- `enum bpf_map_type` defines public map kinds through `BPF_MAP_TYPE_INSN_ARRAY`, including deprecated cgroup storage aliases and newer storage, ring buffer, user ring buffer, arena, bloom filter, struct ops, devmap/cpumap, sockmap/sockhash, and map-in-map types.
- `enum bpf_prog_type` defines public program categories through `BPF_PROG_TYPE_NETFILTER`, with a warning that tracing-related program types are tied to kernel-internal data layout and are not stable across kernels.
- `enum bpf_attach_type`, `MAX_BPF_ATTACH_TYPE`, `enum bpf_link_type`, `MAX_BPF_LINK_TYPE`, and `enum bpf_perf_event_type` define attach/link/perf event selector spaces for cgroup, tracing, XDP, TCX, netkit, netfilter, sockmap, multi-probe, LSM, struct ops, and session-style tracing attachments.
- Attach and load flags define cgroup hierarchy behavior (`BPF_F_ALLOW_OVERRIDE`, `BPF_F_ALLOW_MULTI`), ordered replacement controls (`BPF_F_REPLACE`, `BPF_F_BEFORE`, `BPF_F_AFTER`, `BPF_F_ID`, `BPF_F_PREORDER`), verifier/load behavior (`BPF_F_STRICT_ALIGNMENT`, `BPF_F_ANY_ALIGNMENT`, `BPF_F_SLEEPABLE`, XDP fragment/device-bound flags, and test-only verifier flags), and specialized link flags for kprobe/uprobe multi and netfilter defrag.
- Pseudo-instruction constants define verifier/JIT interpretation of `ldimm64` and calls: map FD/index references, map value references, BTF IDs, function pointers, BPF-to-BPF calls, kfunc calls, and address-space casts.
- Map operation and map creation flags define update semantics (`BPF_ANY`, `BPF_NOEXIST`, `BPF_EXIST`, `BPF_F_LOCK`, CPU/all-CPU variants), allocation and access behavior (`BPF_F_NO_PREALLOC`, `BPF_F_NO_COMMON_LRU`, NUMA, read/write permissions, mmapable maps, inner maps, token FD, arena fault/conversion behavior, ringbuf overwrite).
- `struct bpf_stack_build_id`, `BPF_BUILD_ID_SIZE`, `BPF_OBJ_NAME_LEN`, and stream constants expose small supporting ABI records and fixed-size name/tag conventions.
- `union bpf_attr` is the central syscall argument ABI. Its overlays cover map creation; element and batch operations; program load with verifier log, BTF, CO-RE relocation, token, FD array, and signature/keyring fields; object pin/get; program attach/detach; program test run; ID lookup; info query; program query; raw tracepoint; BTF load; task FD query; link create/update/detach; stats; iterator creation; program-map binding; token creation; program stream read; and struct-ops association.
- The helper documentation block provides parseable RST-style comments for many helpers, from `bpf_map_lookup_elem()` through storage helpers near the end of the helper list. It documents return values, side effects, context restrictions, and special verifier invalidation cases.
- `___BPF_FUNC_MAPPER`, compatibility `__BPF_FUNC_MAPPER`, and `enum bpf_func_id` map helper names to stable immediate values used by `BPF_CALL`. The visible mapper assigns `unspec` to 0 and helper IDs through `cgrp_storage_delete` at 211, then emits `__BPF_FUNC_MAX_ID`.
- Helper flag enums define common argument bits for checksum updates, tunnel metadata, stack retrieval, perf output/read, skb room adjustment, local storage creation, branch records, ring buffer wakeup/query, `sk_assign`, BPRM options, and redirect behavior.
- Context and metadata ABI structures visible before the chunk boundary include `struct __sk_buff`, `bpf_tunnel_key`, `bpf_xfrm_state`, `bpf_sock`, `bpf_tcp_sock`, `bpf_sock_tuple`, `bpf_xdp_sock`, `xdp_md`, devmap/cpumap values, `sk_msg_md`, `sk_reuseport_md`, `bpf_prog_info`, `bpf_map_info`, `bpf_btf_info`, `bpf_link_info`, `bpf_token_info`, `bpf_sock_addr`, and the beginning of `bpf_sock_ops`.
- Return/action enums in this chunk include generic BPF return codes, TCX action base values, XDP actions, SK message actions, skb timestamp clock values, and helper mode enums for skb room adjustment, relative byte loads, and LWT encapsulation.

## Control Flow

There is no executable C control flow in the chunk, but the declarations encode several important runtime dispatch paths.

The primary syscall control path is `bpf(cmd, attr, size)`: `enum bpf_cmd` selects which `union bpf_attr` overlay the kernel interprets. For example, `BPF_MAP_CREATE` reads the first anonymous map-create struct, `BPF_PROG_LOAD` reads the program-load overlay, `BPF_LINK_CREATE` reads `attr.link_create`, and `BPF_OBJ_GET_INFO_BY_FD` writes one of the info structures selected by the FD type. The union layout and 8-byte alignment are therefore part of the syscall ABI.

The program-load/verifier path consumes `struct bpf_insn`, instruction-class macros, pseudo-source encodings, program type, expected attach type, map/BTF metadata, log settings, and load flags. The verifier and loader rewrite some pseudo instructions, validate context and helper availability from program/attach type, and use BTF and line/function info fields when supplied.

The helper-call path is encoded by `enum bpf_func_id`: a `BPF_CALL` instruction's immediate value selects a helper implementation. The mapper macro is the authoritative list for helper IDs exposed by this header. Several helpers documented in this chunk explicitly affect later verifier state, such as packet-modifying helpers invalidating direct packet pointers and `bpf_tail_call()` transferring execution to another program without returning on success.

Cgroup attachment comments define effective execution order for inherited programs: child programs run before parent programs, multi-attached programs run FIFO, override and multi modes have distinct replacement/subtree semantics, and `BPF_F_REPLACE` can update a specific existing attachment.

Context structs define what eBPF programs can read or write through verifier-managed metadata. Fields marked as network byte order, host byte order, read-only, or writable drive verifier access rules and helper expectations, even though this header only exposes layout and comments.

The helper documentation has a separate documentation-generation control path: it is intended to be parsed by `scripts/bpf_doc.py` and fed to `rst2man`. The comments warn that trailing whitespace and RST formatting are meaningful for generated manuals.

## State And Data Effects

- The chunk itself has no mutable state, but it defines public ABI state shared between userspace tools, libbpf-style loaders, BPF bytecode, and the kernel.
- `union bpf_attr` fields describe all input and output state exchanged through the `bpf()` syscall in this range: FDs, user pointers, sizes, flags, IDs, verifier logs, BTF blobs, link metadata, query results, statistics enablement, and token creation parameters.
- Map flags and attributes affect kernel object lifetime, memory allocation, per-CPU behavior, mmap behavior, arena page fault behavior, permissions from syscall and program sides, BTF typing, exclusive program hashes, and ring buffer behavior.
- Program-load attributes affect verifier behavior, JIT metadata, CO-RE relocation data, token authorization, signature verification, BTF attachment, map binding through `fd_array`, and load-time logging.
- Link and attach attributes affect persistent link objects, relative ordering, expected revision checks, cookies delivered to programs, probe target lists, netfilter hook parameters, TCX/netkit/cgroup replacement points, and struct-ops map association.
- Helper IDs and helper flags describe operations that may mutate packet buffers, socket state, map contents, timers, ring buffers, local storage, checksums, skb marks/hashes/timestamps, routing decisions, and output streams.
- Info structures (`bpf_prog_info`, `bpf_map_info`, `bpf_btf_info`, `bpf_link_info`, `bpf_token_info`) expose kernel object state back to userspace, including IDs, names, tags, BTF IDs, netns identity, runtime counters, JIT/xlated instruction pointers, map IDs, link target details, allowed token capabilities, and probe/link-specific metadata.
- Context structures mirror selected kernel state for program execution contexts. Their append-only comments are ABI invariants: new fields can be added at the end, but reordering or resizing visible fields would break existing BPF programs and userspace consumers.

## Dependencies

- This header depends directly on UAPI scalar and alignment types from `linux/types.h` and common classic-BPF instruction macros from `linux/bpf_common.h`.
- The syscall ABI declared here is consumed by userspace loaders, kernel `bpf()` syscall handlers, verifier code, JITs, BTF loaders, bpffs object pinning, and link/attach management code.
- The helper mapper and `enum bpf_func_id` must stay synchronized with actual helper implementations and verifier helper-availability tables. The comment near `bpf_link_type` also requires corresponding `BPF_LINK_TYPE(type, name)` entries in `bpf_types.h` to keep string tables synchronized.
- Context structs reference kernel-facing type names in comments or pointer wrappers, such as `struct sk_buff`, `xdp_buff`, `bpf_sock`, `task_struct`, `seq_file`, `path`, `inode`, `file`, and `cgroup`; many are opaque to UAPI consumers but meaningful to verifier and BTF-aware tooling.
- Network-related declarations assume protocol constants and byte-order conventions from surrounding Linux UAPI headers and kernel networking code. Comments specifically call out network byte order for IPv4/IPv6 addresses and ports, and reference TCP sock-ops flags from `uapi/linux/tcp.h`.
- The parseable helper documentation depends on `scripts/bpf_doc.py`, RST conventions, and `rst2man`; formatting changes can affect generated manual pages even when C compilation is unaffected.
- BTF and CO-RE fields depend on BTF record formats such as `bpf_func_info`, `bpf_line_info`, and CO-RE relocation records, some of which are only partly visible or referenced in this slice.

## Risks And Invariants

- This file is UAPI. Numeric values, struct field order, field sizes, alignment, and enum ordering are ABI-sensitive. Reusing, renumbering, or moving entries can silently break existing bytecode, userspace loaders, pinned objects, or syscall callers.
- `union bpf_attr` is especially sensitive because each `cmd` interprets the same memory through a different overlay. Adding fields must preserve alignment and must be handled by kernel-side size/version checks.
- Helper IDs are encoded in BPF bytecode immediates. The mapper is effectively frozen, as noted by the comment directing new functionality toward kfuncs rather than new helpers. Reordering helpers would break existing programs.
- Context structs marked append-only must only grow at the end. Existing fields are verifier-visible and often accessed by compiled BPF programs through fixed offsets.
- Several constants intentionally reuse names or values across different command domains, for example `BPF_F_LINK` as an attachment alias/commented self-reference and as a map creation flag, and clock timestamp deprecated aliases overlapping with newer names. Consumers must interpret flags in the command-specific domain.
- Comments and documentation are part of tooling behavior. The helper docs warn that trailing whitespace and RST formatting affect generated man pages, so whitespace-only edits can still be behaviorally relevant.
- The chunk ends mid-structure and mid-comment. Any chunk-local syntax or ABI completeness check will fail unless it accounts for continuation beyond line 6944.
- Tracing program types are explicitly not stable across kernel versions because they expose kernel-internal data structures. Tools using these declarations must treat tracing BPF compatibility as kernel-specific.
- Some comments contain typos preserved from source (`prod_id`, `termintaing`, `unregesitered`, and similar). Fixing spelling in UAPI comments is usually low-risk for C consumers but can still perturb generated documentation and downstream text parsers.

## Unresolved Cross-Chunk References

- `struct bpf_sock_ops` continues after line 6944. The visible portion reaches `bytes_received`, `bytes_acked`, `sk`, and the start of a comment describing `skb_data`/`skb_data_end`; later fields, callback flags, sock-ops operation enums, and TCP state/options constants are outside this chunk.
- The include guard and complete header close outside this chunk. This requested range is not a standalone compilable header fragment.
- Later context structs and helper-related definitions after line 6944 are not covered here, including the remainder of sock-ops metadata and subsequent FIB, flow-keys, line-info, lock/timer/dynptr/list/tree-related declarations.
- Kernel-side implementations for all syscall commands, map types, program types, helpers, verifier rules, JIT behavior, and link operations are outside this header. This chunk defines their public ABI but not their enforcement logic.
- Synchronization targets such as `bpf_types.h`, helper implementation tables, verifier allowlists, `scripts/bpf_doc.py`, and BTF/CO-RE structure definitions must be checked in other files to validate that the declarations remain in sync.

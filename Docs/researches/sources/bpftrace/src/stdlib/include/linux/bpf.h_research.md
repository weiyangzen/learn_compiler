# Research: sources/bpftrace/src/stdlib/include/linux/bpf.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpftrace/src/stdlib/include/linux/bpf.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpftrace/src/stdlib/include/linux/bpf.h/chunk-e2ec9b2387ed-00001-of-00002_research.md` |
| 2 | 262144-282184 | `Docs/researches/chunks/sources/bpftrace/src/stdlib/include/linux/bpf.h/chunk-e2ec9b2387ed-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e2ec9b2387ed-00001-of-00002`

## `sources/bpftrace/src/stdlib/include/linux/bpf.h`

**Purpose:** UAPI-style Linux eBPF header bundled under bpftrace stdlib. It defines eBPF instruction encodings, syscall command IDs, map/program/link/attach types, syscall ABI structures, helper IDs, helper flags, and user-visible context/metadata structs used by BPF programs and tooling.

**Important symbols/configuration:**
- Instruction ABI: `struct bpf_insn`, `BPF_ALU64`, `BPF_JMP32`, `BPF_DW`, `BPF_ATOMIC`, `BPF_PSEUDO_*`, register IDs `BPF_REG_0` through `BPF_REG_10`.
- Syscall API: `enum bpf_cmd`, `union bpf_attr`, `BPF_MAP_CREATE`, `BPF_PROG_LOAD`, `BPF_LINK_CREATE`, `BPF_TOKEN_CREATE`, batch map commands, BTF commands, link commands.
- Object taxonomy: `enum bpf_map_type`, `enum bpf_prog_type`, `enum bpf_attach_type`, `enum bpf_link_type`, `enum bpf_perf_event_type`.
- Helper ABI: documentation block plus `___BPF_FUNC_MAPPER`, `enum bpf_func_id`, mapping helpers `BPF_FUNC_*` to stable integer IDs `0..211`.
- Public BPF context structs: `__sk_buff`, `xdp_md`, `sk_msg_md`, `sk_reuseport_md`, `bpf_sock_addr`, `bpf_sock_ops`, plus object info structs `bpf_prog_info`, `bpf_map_info`, `bpf_btf_info`, `bpf_link_info`.
- Map/value layouts: `bpf_devmap_val`, `bpf_cpumap_val`, `bpf_lpm_trie_key*`, `bpf_cgroup_storage_key`, stack build ID and tunnel/XFRM structs.
- Flags are numerous and ABI-sensitive: map flags `BPF_F_*`, program load flags, attach flags, helper flags, ring buffer flags, redirect flags, dynptr/ringbuf related helper IDs.

**Dependencies:** Includes `<linux/types.h>` and `<linux/bpf_common.h>`, relying on Linux fixed-width typedefs such as `__u32`, `__u64`, `__aligned_u64`, `__be16`, `__be32`. The visible code is pure C header content with syscall/ABI declarations and no implementation bodies.

**Integration role:** In bpftrace this header likely supplies a vendored kernel UAPI surface for compiling/parsing BPF-related code independent of the host system headers. Because helper IDs, syscall structs, enum values, and context layouts are ABI contracts with the kernel/verifier, consumers must treat the numeric ordering and struct layout as stable.

**Risks:**
- ABI drift risk: this vendored copy contains newer items such as `BPF_MAP_TYPE_ARENA`, `BPF_TOKEN_CREATE`, `BPF_LINK_TYPE_SOCKMAP`, `BPF_TRACE_KPROBE_SESSION`, and helper IDs through `BPF_FUNC_cgrp_storage_delete`; older kernels may not support all values.
- Layout risk: comments repeatedly state fields can only be appended to structs like `__sk_buff`, `xdp_md`, and map-value layouts. Reordering or inserting fields would break user/kernel ABI expectations.
- Helper list risk: `___BPF_FUNC_MAPPER` says the helper list is effectively frozen; numeric helper IDs must not be renumbered.
- Compatibility traps: deprecated aliases remain, e.g. `BPF_MAP_TYPE_CGROUP_STORAGE`, `BPF_MAP_TYPE_PERCPU_CGROUP_STORAGE`, old probe-read helpers, and timestamp enum aliases.
- The chunk ends mid-definition inside `enum` for `BPF_SOCK_OPS_*`; this is a partial file view, so later constants, structs, and closing guards are not visible here.

**Study notes:**
- Read `union bpf_attr` as the central syscall ABI: each anonymous struct corresponds to a `bpf()` command family.
- For compiler/tooling work, the key stable surfaces are instruction encodings, helper IDs, map/program/attach enums, and context structs exposed to BPF programs.
- Many helper docs encode verifier constraints: pointer invalidation after packet mutation helpers, required NULL checks for socket lookup helpers, one-lock restrictions for `bpf_spin_lock`, and dynptr/ringbuf lifetime rules.
- Endianness is explicit in comments: several socket/IP fields are stored in network byte order while some ports are host byte order.
- The `__bpf_md_ptr` macro wraps metadata pointers in 8-byte-aligned unions, which matters for cross-architecture ABI layout.

### Chunk 2: `chunk-e2ec9b2387ed-00002-of-00002`

## `sources/bpftrace/src/stdlib/include/linux/bpf.h`

Partial UAPI header view defining BPF constants, enums, and ABI structs exposed to BPF programs and userspace tooling. This chunk is mostly Linux kernel ABI surface: numeric enum values, packed/aligned struct layouts, callback IDs, helper flags, and metadata formats. For bpftrace, this header likely supports compilation/type knowledge for BPF programs that interact with kernel BPF APIs.

Purpose:
- Defines socket-ops callback flags and operation IDs, TCP state constants, TCP BPF sockopt names, device cgroup context, FIB lookup ABI, flow dissector keys, BTF/CO-RE metadata, timers, dynptr/list/rbtree opaque structs, and lookup/sysctl/sockopt program contexts.
- Maintains ABI-sensitive layouts through fixed-width integer types, explicit byte-order types, unions, padding, and alignment attributes.

Important symbols/configuration:
- `BPF_SOCK_OPS_*`: sock_ops callback IDs and flags, including TCP lifecycle callbacks, RTT/RTO/retransmit events, TCP header option parsing/writing callbacks, and timestamping callbacks.
- `BPF_TCP_*`: BPF-visible TCP state values; comment notes kernel-side build checks against TCP’s native state enum.
- `TCP_BPF_*` and `SK_BPF_CB_FLAGS`: BPF sockopt names for initial congestion window, send cwnd clamp, delayed ACK/RTO controls, SYN packet extraction, and sock ops callback flag access.
- `struct bpf_fib_lookup`: central ABI for `bpf_fib_lookup`, with input/output unions for IPv4/IPv6 routing, MTU result, VLAN output, table ID, policy mark, and source/destination MACs.
- `BPF_FIB_LOOKUP_*` and `BPF_FIB_LKUP_RET_*`: lookup flags and return codes.
- `struct bpf_flow_keys`: parsed packet flow metadata for flow dissector programs.
- `struct bpf_sockopt`, `struct bpf_sk_lookup`, `struct bpf_sysctl`: context structs for BPF program types.
- `struct bpf_core_relo` and `enum bpf_core_relo_kind`: CO-RE relocation ABI emitted by LLVM, consumed by libbpf/kernel.
- `struct bpf_timer`, `bpf_dynptr`, `bpf_wq`, list/rbtree/refcount structs: opaque map-value-compatible kernel-managed objects with explicit alignment.

Dependencies:
- Depends on prior typedefs/macros visible elsewhere in the file, including `__u8`, `__u16`, `__u32`, `__u64`, `__s32`, `__be16`, `__be32`, and `__bpf_md_ptr`.
- Uses GCC attributes such as `packed`, `aligned(2)`, `aligned(4)`, and `aligned(8)`.
- BTF/CO-RE section depends conceptually on LLVM emission, libbpf relocation handling, and kernel BTF type IDs, as described in comments.

Integration role:
- This is ABI, not ordinary implementation logic. Consumers must treat numeric enum values and struct layouts as stable contracts.
- bpftrace can use these definitions to compile scripts/programs that reference kernel BPF contexts, helper flags, socket operations, routing lookup structs, or BTF-related metadata.
- CO-RE definitions are especially relevant to binary/tooling workflows because they describe relocation records embedded in BPF ELF/BTF data.

Risks:
- Changing enum ordering or numeric values can break kernel/userspace ABI compatibility.
- Struct layout changes are high risk because verifier/kernel helpers expect exact offsets, sizes, padding, and alignment.
- Unions in `struct bpf_fib_lookup` have context-dependent input/output meaning; misuse can cause incorrect routing behavior or stale-field assumptions.
- Comments repeatedly note “add new fields at the end” / “new entries only at the end”; violating that would break existing compiled BPF objects.
- `struct bpf_raw_tracepoint_args { __u64 args[0]; }` uses a flexible zero-length array pattern; tooling must handle variable trailing data.

Study notes:
- Read this file as an ABI map: constants tell BPF programs what operations, flags, and return codes mean; structs define verifier-visible memory layouts.
- The sock_ops section is callback-driven: programs inspect `sock_ops->op` and use callback-specific args/data availability.
- TCP header option callbacks have strict sequencing: reserve length first, write later, with different skb data availability.
- CO-RE relocation comments are valuable: `access_str_off` encodes field/type/enum access differently depending on `kind`.
- Opaque structs are intentionally not user-inspectable; only their size/alignment matters to BPF map values and helper/kfunc APIs.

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

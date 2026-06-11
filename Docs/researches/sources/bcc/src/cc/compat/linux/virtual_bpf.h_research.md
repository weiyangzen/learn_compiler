# Research: sources/bcc/src/cc/compat/linux/virtual_bpf.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bcc/src/cc/compat/linux/virtual_bpf.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bcc/src/cc/compat/linux/virtual_bpf.h/chunk-50d69856d155-00001-of-00002_research.md` |
| 2 | 262144-285072 | `Docs/researches/chunks/sources/bcc/src/cc/compat/linux/virtual_bpf.h/chunk-50d69856d155-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-50d69856d155-00001-of-00002`

## `sources/bcc/src/cc/compat/linux/virtual_bpf.h`

This chunk is a large vendored snapshot of Linux eBPF UAPI definitions, embedded as a raw string literal (`R"********(`). It defines the compile-time contract for BPF instructions, syscalls, maps, program/link/attach types, helper IDs, flags, and user-visible ABI structs such as `bpf_insn`, `bpf_attr`, `__sk_buff`, `xdp_md`, `bpf_prog_info`, `bpf_map_info`, `bpf_link_info`, `bpf_sock`, and `bpf_sock_ops`. The long comment block is not incidental: it documents syscall commands and helper semantics alongside the ABI, which matters if this text is consumed by tooling or emitted into generated headers.

Important symbols/configuration in the visible chunk:
- Core opcode/ISA constants: `BPF_ALU64`, `BPF_JMP32`, `BPF_DW`, `BPF_ATOMIC`, `BPF_MOV`, `BPF_CALL`, `BPF_EXIT`, pseudo encodings such as `BPF_PSEUDO_MAP_FD`, `BPF_PSEUDO_BTF_ID`, `BPF_PSEUDO_CALL`.
- ABI enums: `enum bpf_cmd`, `bpf_map_type`, `bpf_prog_type`, `bpf_attach_type`, `bpf_link_type`, `bpf_perf_event_type`, `bpf_func_id`, `xdp_action`, `bpf_ret_code`, plus many helper-flag enums.
- Syscall payload union: `union bpf_attr` is the main userspace/kernel ABI surface; each anonymous struct corresponds to a `bpf()` command and must stay layout-compatible.
- Helper numbering: `___BPF_FUNC_MAPPER` and `enum bpf_func_id` freeze helper IDs used in `BPF_CALL` immediates.
- User-visible context/layout structs: `__sk_buff`, `bpf_sock`, `bpf_tcp_sock`, `sk_msg_md`, `sk_reuseport_md`, `xdp_md`, `bpf_devmap_val`, `bpf_cpumap_val`. Comments repeatedly note “new fields can only be added to the end,” emphasizing append-only ABI evolution.

Dependencies visible here are minimal but foundational: `#include <linux/types.h>` and `#include <linux/bpf_common.h>`. Everything else in the chunk is self-contained ABI text. The integration role appears to be providing a private, compiler-facing BPF header snapshot so the repository can parse/compile BPF-related code without depending on the host kernel headers matching the expected feature set.

Main risks in this file are ABI drift and silent skew against upstream Linux. Enum ordering, helper IDs, struct field order/alignment, and flag values are all protocol-level contracts; a stale snapshot can miscompile programs or generate wrong syscall payloads even if compilation succeeds. Deprecated aliases (`BPF_MAP_TYPE_CGROUP_STORAGE`, `BPF_MAP_TYPE_PERCPU_CGROUP_STORAGE`) and recently added commands/types/helpers show this file spans multiple kernel eras, so consumers must know which subset is actually supported at runtime. The raw-string embedding also means edits are mechanically fragile: one malformed delimiter or copied upstream change can break the surrounding generator/consumer rather than just C preprocessing.

Study notes:
- Treat `union bpf_attr`, `enum bpf_func_id`, and user-visible structs as the highest-value ABI surfaces.
- The helper-doc block is useful for semantic research, but the numeric mappings in `___BPF_FUNC_MAPPER` are the hard compatibility boundary.
- Because this chunk ends mid-`struct bpf_sock_ops`, any conclusions about later structs/helpers/constants should be limited to what is visible here.

### Chunk 2: `chunk-50d69856d155-00002-of-00002`

## `sources/bcc/src/cc/compat/linux/virtual_bpf.h`

This chunk is a compatibility copy of Linux BPF UAPI surface area. It defines ABI-visible enums, structs, flags, and opaque handles that BCC-side code can compile against without depending on the host kernel headers at build time. The content here is declarative rather than algorithmic, but it is high-risk because layout, enum ordering, and comments encode kernel contract details.

- Purpose:
  Exposes BPF-facing socket operations, FIB lookup, flow dissector, BTF/CO-RE relocation metadata, sysctl/sockopt contexts, tracing/task FD types, and newer opaque kernel-managed BPF objects (`bpf_timer`, `bpf_dynptr`, list/rbtree nodes, refcount, workqueue).

- Important symbols/configuration:
  `BPF_SOCK_OPS_*` enums define callback flags and callback op IDs for `sock_ops` programs, including header-option parse/write hooks and timestamping callbacks.
  `BPF_TCP_*` mirrors kernel TCP state numbering; comment explicitly notes build checks against kernel TCP state values.
  `TCP_BPF_*` socket option IDs expose BPF-controlled TCP tuning and SYN packet access.
  `struct bpf_fib_lookup` is a major ABI struct with many input/output unions; behavior changes based on address family and lookup flags such as `BPF_FIB_LOOKUP_DIRECT`, `..._OUTPUT`, `..._TBID`, `..._MARK`.
  `struct bpf_flow_keys` carries parsed packet flow identity for flow-dissector programs.
  `struct bpf_line_info`, `struct bpf_func_info`, `struct bpf_core_relo`, and `enum bpf_core_relo_kind` are loader/debug/BTF metadata contracts rather than runtime packet-processing data.
  Opaque structs (`bpf_timer`, `bpf_wq`, `bpf_dynptr`, `bpf_list_head`, `bpf_rb_node`, etc.) depend on exact size/alignment, enforced here with `__attribute__((aligned(...)))`.
  `struct bpf_insn_array_value` is specific to `BPF_MAP_TYPE_INSN_ARRAY` and records verifier-adjusted translated/JIT offsets.

- Dependencies visible in the chunk:
  Relies on prior definitions in this header for scalar types/macros such as `__u32`, `__u64`, `__be16`, `__be32`, `__s32`, and `__bpf_md_ptr`.
  References forward-declared or earlier-defined BPF types like `struct bpf_sock`.
  Semantics are tightly coupled to kernel/libbpf/LLVM behavior: CO-RE relocation comments explicitly describe LLVM-emitted metadata consumed by libbpf and then the kernel.

- Integration role:
  This header is a translation boundary between BCC userland tooling and kernel BPF ABI. Code generators, loaders, compat shims, and any C/C++ code building BPF program support structures depend on these exact constants and field layouts. The chunk especially supports advanced program types: `sock_ops`, flow dissector, sysctl, sockopt, SK_LOOKUP, tracing, and CO-RE-aware loading.

- Risks:
  Kernel drift is the main risk. Several comments require append-only enum growth or exact value matching (`BPF_SOCK_OPS_*`, `BPF_TCP_*`), so stale copies can silently break program behavior.
  Union-heavy structs like `bpf_fib_lookup` are easy to misuse because fields switch meaning between input and output and across IPv4/IPv6 modes.
  The opaque structs must preserve exact width/alignment; changing them for style or portability would break ABI.
  Callback flag masks such as `BPF_SOCK_OPS_ALL_CB_FLAGS` and `SK_BPF_CB_MASK` can go stale as new kernel flags appear.

- Study notes:
  Treat this file as ABI documentation, not normal application code.
  For `sock_ops`, study the callback lifecycle: reserve header space in `BPF_SOCK_OPS_HDR_OPT_LEN_CB`, then write in `...WRITE_HDR_OPT_CB`, with parse hooks for received options.
  For `bpf_fib_lookup`, read fields as an in/out packet-routing contract; flags determine which members are meaningful.
  For CO-RE, the key concepts here are relocation kind, root `type_id`, and `access_str_off` encoding of field/array access paths.
  The terminating `#endif /* __LINUX_BPF_H__ */` confirms this is the tail end of a large virtualized kernel header copy.

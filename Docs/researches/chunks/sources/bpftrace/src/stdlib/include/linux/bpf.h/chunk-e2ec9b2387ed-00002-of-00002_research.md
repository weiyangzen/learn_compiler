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

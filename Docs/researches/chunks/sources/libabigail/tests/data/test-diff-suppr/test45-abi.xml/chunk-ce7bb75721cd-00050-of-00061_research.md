## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is a partial ABI XML corpus used by libabigail tests. It describes exported ABI artifacts from several Linux kernel networking translation units, primarily `net/core/*`, using `<abi-instr>` blocks with DWARF-derived declarations, type IDs, source locations, symbol names, sizes, and layout offsets.

Purpose: provide structured ABI input for diff/suppression testing. The XML captures function signatures, global variables, struct/union/enum layouts, pointer/function types, typedefs, array bounds, and ELF symbol IDs. The visible data is not executable code; it is binary-interface metadata.

Important visible ABI groups:

- `net/core/skbuff.c`: exported skb helpers such as `skb_segment`, `skb_gro_receive`, `skb_to_sgvec`, `skb_cow_data`, timestamping helpers, checksum helpers, VLAN/MPLS helpers, and skb extension functions.
- `net/core/datagram.c`: datagram receive/free/drop/copy helpers including `__skb_recv_datagram`, `skb_recv_datagram`, `skb_copy_datagram_iter`, `zerocopy_sg_from_iter`, and `datagram_poll`.
- `net/core/stream.c`: stream socket wait/error/queue cleanup APIs.
- `net/core/scm.c`: socket control-message ABI, including visible layouts for `scm_cookie`, `scm_fp_list`, `scm_creds`, and timestamping support.
- `net/core/gen_stats.c` and `gen_estimator.c`: generic netlink/statistics estimator ABI, including copy/start/finish helpers and `gnet_stats_rate_est64`.
- `net/core/net_namespace.c`: namespace globals and per-net operation registration ABI, including `pernet_operations`, `init_net`, `net_namespace_list`, and register/unregister functions.
- `net/core/secure_seq.c`: secure sequence/ephemeral-port helpers for IPv4/IPv6.
- `net/core/flow_dissector.c`: extensive flow dissector ABI, including `flow_dissector`, `flow_keys`, key structs/enums, conntrack/nexthop/FIB-related layouts, global dissectors, and hash/dissection functions.
- `net/core/sysctl_net_core.c`: exported sysctl integer globals.
- `net/core/dev.c`: large network-device ABI surface: device lookup, registration, notifier, queue, XPS/RPS, transmit/receive, NAPI/GRO, upper/lower device graph, MTU/MAC/configuration, stats, allocation, and logging functions.

Dependencies are represented by referenced Linux kernel header types: networking headers, socket/skbuff structures, netfilter conntrack structures, nexthop/FIB structures, generic stats, namespace operations, timers, lists, RCU callbacks, atomic/refcount types, and uapi structs/enums. Cross-references are by `type-id-*`; many referenced IDs are defined outside this chunk, so exact C type names are only available where declarations appear here.

Integration role: this file is likely consumed by libabigail test tooling as a stable ABI fixture. The visible chunk gives the diff engine a rich ABI surface with exported functions, globals, anonymous unions/structs, bit offsets, flexible arrays, const/pointer qualifications, variadic functions, and callback function pointer types.

Risks and care points:

- Type IDs are globally significant inside the XML; editing one declaration without updating references can corrupt the fixture.
- Struct layout fields include bit offsets and sizes, so seemingly small header-layout changes are ABI-relevant.
- Several declarations are anonymous structs/unions and flexible/infinite arrays; these are useful edge cases for ABI comparison.
- Many functions are global ELF symbols; suppressions may depend on exact `elf-symbol-id`, source path, or parameter type IDs.
- This is a chunk only, so earlier/later type definitions and XML document framing are not visible.

Study notes: treat this as generated ABI data, not source implementation. For test behavior, focus on symbol names, type layout metadata, and source-path grouping under each `<abi-instr>`. The densest ABI coverage in this fragment is `flow_dissector.c` and `dev.c`, which provide many interconnected kernel networking types and exported APIs.

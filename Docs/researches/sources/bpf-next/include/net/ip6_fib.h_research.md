# Research: sources/bpf-next/include/net/ip6_fib.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/ip6_fib.h`
Defines the IPv6 forwarding information base contract: route/table/config structs (`fib6_config`, `fib6_node`, `fib6_info`, `rt6_info`, `fib6_table`, `fib6_result`), notifier payloads, walkers, GC helpers, and lookup/add/delete/update APIs. It depends on IPv6 route types, netlink, dst/flow, IPv4 FIB-common types (`fib_nh_common`), RCU, and optional configs such as `CONFIG_IPV6_SUBTREES`, `CONFIG_IPV6_MULTIPLE_TABLES`, `CONFIG_BPF_SYSCALL`; integration-wise it is the central header between IPv6 routing core, nexthop handling, GC, proc/seq dumps, policy routing, and BPF iterators. Main risks are heavy lock/RCU coupling (`fib6_node`, gc lists, cookies/sernums, expiry bits) and many config-gated stubs that change semantics; study the lifetime rules around `fib6_info_hold/release`, subtree/source-specific routing, multipath siblings, and the indirect-call policy lookup path first.

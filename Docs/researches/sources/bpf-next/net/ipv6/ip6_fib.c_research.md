# Research: sources/bpf-next/net/ipv6/ip6_fib.c

Source group: `group-004078-eb50c7a0684b`
Grouped report: `Docs/researches/groups/group-004078-eb50c7a0684b_research.md`

## `sources/bpf-next/net/ipv6/ip6_fib.c`
- Purpose: main IPv6 FIB/radix-tree implementation: table lifecycle, route insert/delete/replace, lookup scaffolding, walkers/dumps, notifier fanout, GC, and `/proc` iteration.
- Important symbols: `fib6_info_alloc()/destroy_rcu()`, `fib6_new_table()/fib6_get_table()`, `fib6_add()`, `fib6_del()`, `fib6_add_1()`, `fib6_add_rt2node()`, `fib6_repair_tree()`, `fib6_walk*()`, `fib6_run_gc()`, `inet6_dump_fib()`.
- Dependencies/config: heavily tied to per-net IPv6 state, RCU, rtnetlink, notifier chains, nexthop API, subtree support via `CONFIG_IPV6_SUBTREES`, multiple tables via `CONFIG_IPV6_MULTIPLE_TABLES`, and procfs/BPF iterators.
- Integration role: this is the core IPv6 routing database implementation underlying lookups, netlink route management, notifications, exception aging, and route dumps.
- Risks: very high mutation complexity around RCU pointers, walker state repair, multipath sibling accounting, and intermediate-node cleanup; replacement/add semantics depend on netlink flag combinations and are easy to misread; purge paths must release cached per-cpu routes and exception tables before freeing routes.
- Study notes: the tree stores route lists per node ordered by metric, with ECMP sibling linkage across equal-metric routes; serial numbers (`fn_sernum`) are used to invalidate cached traversals/dumps after tree mutation.

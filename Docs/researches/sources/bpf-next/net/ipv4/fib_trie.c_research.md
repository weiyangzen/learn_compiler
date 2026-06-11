# Research: sources/bpf-next/net/ipv4/fib_trie.c

Source group: `group-004064-650bb1264e15`
Grouped report: `Docs/researches/groups/group-004064-650bb1264e15_research.md`

## `sources/bpf-next/net/ipv4/fib_trie.c`
- Purpose: IPv4 FIB implementation using an LC-trie/LPC-trie variant for route storage, longest-prefix lookup, insertion/deletion, route dumping, notifier emission, and `/proc` introspection.
- Important symbols: `struct key_vector` is the core trie node/leaf shape; `struct tnode` adds parent/child metadata; `struct trie` is table state; `fib_table_lookup()`, `fib_table_insert()`, `fib_table_delete()`, `resize()/inflate()/halve()/collapse()` are the core algorithms; `fib_find_alias()` defines alias ordering by suffix length, table id, DSCP, and priority.
- Dependencies/config: heavy use of RTNL + RCU split ownership (`node_parent` vs `node_parent_rcu`, `get_child` vs `get_child_rcu`); optional stats under `CONFIG_IP_FIB_TRIE_STATS`; procfs views under `CONFIG_PROC_FS`; notifier integration via `call_fib4_notifier(s)` and route netlink export via `fib_dump_info()` / `rtmsg_fib()`.
- Integration role: backs `struct fib_table->tb_data` for IPv4 routing tables, cooperates with `fib_info`, `fib_alias`, nexthop selection, route cache flushing, hardware offload flag updates, and per-net FIB table iteration.
- Risks/study notes: the resize path is the hardest part to reason about because it rewrites trie topology under RTNL while relying on RCU for readers; suffix-length propagation (`slen`) is central to longest-prefix backtracking; alias replacement/deletion has notifier side effects and rollback paths; memory reclamation is intentionally throttled by `sysctl_fib_sync_mem` to avoid excessive `synchronize_net()` cost.

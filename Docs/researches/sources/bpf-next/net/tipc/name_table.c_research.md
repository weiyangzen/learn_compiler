# Research: sources/bpf-next/net/tipc/name_table.c

Source group: `group-004150-267311224e23`
Grouped report: `Docs/researches/groups/group-004150-267311224e23_research.md`

## `sources/bpf-next/net/tipc/name_table.c`
- Purpose: main in-kernel service publication database, lookup engine, subscription notifier, and netlink dumper for TIPC names.
- Important symbols/data structures: `struct service_range` stores an interval tree node plus `local_publ`/`all_publ` lists; `struct tipc_service` buckets ranges per service type; augmented RB-tree helpers (`RB_DECLARE_CALLBACKS_MAX`, `service_range_match_first/next`) implement interval overlap lookup.
- Core flows: `tipc_nametbl_insert_publ()/remove_publ()`, `tipc_nametbl_publish()/withdraw()`, anycast/group/multicast lookup helpers, subscription attach/detach, init/stop, and name-table netlink dump pagination.
- Dependencies/integration: depends on `name_distr`, `subscr`, `bcast`, `node`, `group`, and netlink. It is the authoritative backing store that sockets, routing, and name distribution all consult.
- Risks/study notes: concurrency is layered (`tn->nametbl_lock`, per-service `spinlock_t`, RCU, `cluster_scope_lock` in adjacent code); lookups mutate list order for round-robin/closest-first behavior; duplicate detection in `tipc_service_insert_publ()` is keyed by `key`, `ref`, and maybe `node`, so remote/local semantics matter when auditing correctness.

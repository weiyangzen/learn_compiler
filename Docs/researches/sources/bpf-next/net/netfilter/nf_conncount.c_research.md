# Research: sources/bpf-next/net/netfilter/nf_conncount.c

Source group: `group-004107-542d3fa1039b`
Grouped report: `Docs/researches/groups/group-004107-542d3fa1039b_research.md`

## `sources/bpf-next/net/netfilter/nf_conncount.c`
- Purpose: tracks/counts conntrack entries per arbitrary key for connlimit-style matches, using per-key linked lists stored in hashed RB trees.
- Important symbols/configuration: `CONNCOUNT_SLOTS` shards global trees and locks; `struct nf_conncount_data` owns per-slot `rb_root`, workqueue GC state, and key length; `nf_conncount_add_skb`, `nf_conncount_count_skb`, and `insert_tree/count_tree` are core APIs; GC is split between per-list cleanup and deferred `tree_gc_worker`.
- Dependencies/integration/risk/study notes: relies on conntrack tuple extraction/lookups (`nf_ct_get_tuplepr`, `nf_conntrack_find_get`), per-CPU timing heuristics, and SLAB caches for RB nodes/tuple nodes. Risks are duplicate insertion races around unconfirmed conntracks, partial GC leaving empty RB nodes until worker runs, and lock ordering between slot lock and per-list lock. Study the add path (`__nf_conncount_add`) together with `find_or_evict` to understand its stale-entry policy.

# Research: sources/bpf-next/net/netfilter/nf_conntrack_core.c

Source group: `group-004107-542d3fa1039b`
Grouped report: `Docs/researches/groups/group-004107-542d3fa1039b_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_core.c`
- Purpose: main conntrack engine: tuple extraction, hash table management, allocation/free, lookup, confirmation, clash resolution, GC/early drop, per-net init/cleanup, event hooks, and public utility APIs.
- Important symbols/configuration: global hash state (`nf_conntrack_hash`, `nf_conntrack_htable_size`, `nf_conntrack_max`, `nf_conntrack_generation`, `nf_conntrack_locks[]`); lookup/hash helpers (`hash_conntrack_raw`, `____nf_conntrack_find`, `nf_conntrack_find_get`); lifecycle paths (`init_conntrack`, `resolve_normal_ct`, `nf_conntrack_in`, `__nf_conntrack_confirm`, `nf_conntrack_hash_check_insert`, `nf_ct_delete`, `nf_conntrack_hash_resize`); GC is driven by `conntrack_gc_work`.
- Dependencies/integration/risk/study notes: central dependency hub for helpers, expectations, extensions, NAT, BPF kfunc registration, ecache, per-protocol trackers, netns, and RCU/SLAB_TYPESAFE_BY_RCU semantics. Major risks are concurrency and lifetime complexity: seqcount-assisted resize, dual-hash insertion, clash resolution, ext-gen invalidation, early drop under pressure, and careful confirmed/dying/refcount ordering. Study in layers: packet path (`nf_conntrack_in`), allocation/confirm path, lookup/hashing, then cleanup/GC.

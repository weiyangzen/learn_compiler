# Research: sources/bpf-next/kernel/bpf/hashtab.c

Source group: `group-003902-7b6d28da16f9`
Grouped report: `Docs/researches/groups/group-003902-7b6d28da16f9_research.md`

## `sources/bpf-next/kernel/bpf/hashtab.c`
- Purpose: implements BPF hash-map families: regular hash, LRU hash, per-CPU hash, LRU per-CPU hash, hash-of-maps, batch ops, iterators, and JIT lookup inlining.
- Important symbols: `struct bpf_htab`, `struct htab_elem`, `struct bucket`, `htab_map_alloc_check/alloc/free`, `__htab_map_lookup_elem`, `htab_map_gen_lookup`, `htab_map_update_elem`, LRU/percpu variants, batch lookup/delete helpers, iterator support, `htab_*_map_ops`.
- Configuration/details: flags are constrained by `HTAB_CREATE_FLAG_MASK`; LRU requires prealloc; `BPF_F_NO_COMMON_LRU` is only valid on LRU maps; `BPF_F_ZERO_SEED` is admin-gated; per-CPU value size is bounded by `PCPU_MIN_UNIT_SIZE`.
- Dependencies: RCU nulls lists, raw rqspinlocks for bucket locking, `bpf_mem_alloc` for non-prealloc maps, `pcpu_freelist` and `bpf_lru`, BTF record destructors, map-in-map fd translation, seq-file iterators.
- Integration role: exposes multiple `bpf_map_ops` tables tailored to map flavor, including specialized JIT lookup generators and per-flavor lookup/update/delete semantics. Also provides user batch APIs and BPF iterator traversal over map contents.
- Risks: locking/lifetime rules are subtle, especially with RT constraints, LRU lock ordering, and user-copy outside RCU sections. Prealloc and non-prealloc paths differ materially. Per-CPU maps have special copy/initialization semantics. Map-of-maps updates must balance fd-derived inner map refs correctly.
- Study notes: keep four axes separate while reading: prealloc vs dynamic allocation, plain vs LRU eviction, global vs per-CPU values, and scalar values vs inner-map pointers. The map-op tables at the bottom are a useful index into the variant-specific behavior.

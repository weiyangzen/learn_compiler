# Research: sources/bpf-next/kernel/bpf/bloom_filter.c

Source group: `group-003898-fd943bc7291b`
Grouped report: `Docs/researches/groups/group-003898-fd943bc7291b_research.md`

## `sources/bpf-next/kernel/bpf/bloom_filter.c`
- Purpose: implements keyless BPF bloom-filter map semantics using `map_push_elem` and `map_peek_elem`.
- Important symbols: `struct bpf_bloom_filter`, `hash()`, `bloom_map_push_elem()`, `bloom_map_peek_elem()`, `bloom_filter_map_ops`.
- Configuration: `map_extra` low 4 bits encode hash-function count; `BPF_F_ZERO_SEED` disables randomized seed; bitset size is derived from `max_entries * nr_hash_funcs * 7/5` and rounded to a power of two.
- Dependencies: Jenkins hash (`jhash/jhash2`), random seed generation, generic map allocator/BTF plumbing.
- Integration role: specialized probabilistic membership map with no delete/pop/iteration support.
- Risks: false positives are inherent; oversized `max_entries` can saturate to a 2^32-bit logical bitset mask; value size must remain userspace-accessible (`<= KMALLOC_MAX_SIZE`).
- Study notes: notable distinction is that lookup/update syscalls are intentionally not the main interface; BPF-side semantics are push/peek, not key/value retrieval.

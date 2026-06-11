# Research: sources/bpf-next/lib/rhashtable.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/rhashtable.c`
- Purpose: concurrent, resizable hash table core with RCU-friendly lookups, per-bucket locking, deferred resizing, nested bucket-table fallback, and iterator support.
- Important symbols: allocation helpers (`bucket_table_alloc`, `nested_bucket_table_alloc`), rehash machinery (`rhashtable_rehash_*`), insertion path (`rhashtable_try_insert`, `rhashtable_insert_slow`), walkers (`rhashtable_walk_*`), init/destroy APIs, and nested bucket accessors.
- Dependencies: substantial kernel infra: RCU, workqueues, irq_work, jhash/random, lockdep, vmalloc/kvalloc, `rhashtable_params`, `rht_*` macros/helpers from headers.
- Integration role: general-purpose scalable hash table for kernel subsystems needing concurrent mutation and lookup with amortized resizing.
- Risks: algorithm is subtle: lookups may miss entries during concurrent resize but must never loop forever; insertion may trigger async rehash and nested tables complicate bucket access/locking. Correct caller key/hash/compare setup is essential.
- Study notes: resize policy grows above 75% load and can shrink below 30% when enabled; iterator API is resize-aware and reports `-EAGAIN` so callers can restart. Nested tables are used as a fallback when large contiguous bucket arrays cannot be allocated atomically.

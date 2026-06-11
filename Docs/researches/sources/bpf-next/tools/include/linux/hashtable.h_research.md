# Research: sources/bpf-next/tools/include/linux/hashtable.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/hashtable.h`
Purpose: statically sized hash-table helpers built on `hlist_head`. Important symbols: `DEFINE_HASHTABLE`, `DECLARE_HASHTABLE`, `HASH_SIZE`, `HASH_BITS`, `hash_init`, `hash_add`, `hash_del`, `hash_empty`, and iterator macros like `hash_for_each_possible`. Dependencies/integration: depends on `list.h`, `hash.h`, `log2.h`, `bitops.h`, and `kernel.h`; this is the standard intrusive fixed-bucket table layer. Risk/study note: sizing is compile-time only, and macros like `HASH_BITS()` do not work on pointers, which is why several APIs are macros.

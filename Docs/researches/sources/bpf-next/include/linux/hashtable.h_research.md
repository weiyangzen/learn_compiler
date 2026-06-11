# Research: sources/bpf-next/include/linux/hashtable.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/hashtable.h`
- Purpose: statically sized kernel hash-table macros built on `hlist`.
- Important symbols/config: declaration/init macros (`DEFINE_HASHTABLE`, `DECLARE_HASHTABLE`, `hash_init`), size helpers (`HASH_SIZE`, `HASH_BITS`), add/delete helpers including RCU variants, emptiness/hash-state checks, and iteration macros (`hash_for_each*`, `hash_for_each_possible*`).
- Dependencies/integration: depends on `list`, `hash.h`, `rculist`; expected key hashing via `hash_min()`.
- Risks: table size is compile-time/static; many APIs are macros and depend on actual array objects, not pointers; misuse with wrong `member` or pointer-decayed tables will fail subtly.
- Study notes: RCU and non-RCU traversal APIs are paired consistently; `hash_min()` prefers `hash_32()` for small keys even on 64-bit.

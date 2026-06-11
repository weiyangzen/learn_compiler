# Research: sources/binutils-gdb/gprofng/src/StringMap.h

Source group: `group-000472-8c8043b32979`
Grouped report: `Docs/researches/groups/group-000472-8c8043b32979_research.md`

## `sources/binutils-gdb/gprofng/src/StringMap.h`
- Purpose: template map from C strings to arbitrary values, with sorted-index lookup plus a small hash-table cache.
- Important symbols/config: `hash()` uses `crc64`; entries are stored in chunked arrays (`CHUNK_SIZE`, `HTABLE_SIZE`) and indexed by a sorted `Vector<Entry*>`; `put()`/`get()` fall back to binary search when the one-slot hash cache misses.
- Dependencies/integration: inherits `Map<const char*, Value_t>`, uses `Vector`, `util.h`, and `xstrdup`; used by code such as `Stabs::get_elf_symbols()` for symbol-name lookup.
- Risks/study notes: `hashTable` is only a direct-mapped cache, not a collision-resolving table; correctness depends on the sorted `index`, not the hash buckets; `remove()` is unimplemented and aborts; `clear()` frees keys but retains allocated chunks for reuse.

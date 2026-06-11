# Research: sources/binutils-gdb/gdb/bcache.c

Source group: `group-000284-0cb52af7d5b9`
Grouped report: `Docs/researches/groups/group-000284-0cb52af7d5b9_research.md`

## `sources/binutils-gdb/gdb/bcache.c`
- Purpose: implements a byte-sequence deduplication cache backed by an obstack plus chained hash table.
- Important symbols: `struct bstring` stores next pointer, 16-bit length, 16-bit “half-hash”, and inline payload; `bcache::insert` performs lookup-or-intern; `expand_hash_table` rehashes into larger bucket arrays; `print_statistics` reports dedup and hash quality.
- Dependencies: `gdb_obstack`, allocation helpers like `xmalloc`/`xfree`, `fast_hash`, and GDB printing APIs.
- Integration role: space-saving infrastructure for immutable, repeated binary payloads elsewhere in GDB.
- Risks: `length` is stored in `unsigned short` with no visible explicit guard in `insert`, so callers passing >65535 bytes would truncate metadata; returned pointers are only safe as read-only interned blobs; hash-table performance depends on the quality of `hash` and `compare`.
- Study notes: the “half hash” optimization is the key design detail; it avoids many `memcmp` calls on long chains while preserving simple chained hashing.

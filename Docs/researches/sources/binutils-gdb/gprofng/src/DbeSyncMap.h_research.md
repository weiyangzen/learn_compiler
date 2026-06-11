# Research: sources/binutils-gdb/gprofng/src/DbeSyncMap.h

Source group: `group-000465-6a3aeb6ff32d`
Grouped report: `Docs/researches/groups/group-000465-6a3aeb6ff32d_research.md`

## `sources/binutils-gdb/gprofng/src/DbeSyncMap.h`
Purpose: synchronized hash-bucket map for “get or create” object interning.

Important symbols/configuration: inherits `DbeLock`; buckets are `DbeLinkList<ITEM*>**`; `items` keeps a flat list of all values. Hashing uses `crc64(key) % chunkSize`. There are two matching/creation modes: `(name, checksum)` and `(name, runtimePath, DbeFile*)`.

Dependencies: `DbeLock`, `DbeLinkList`, `vec.h`, `crc64`, and ITEM contracts: `compare(...)`, `create_item(...)`, `get_name()`.

Integration role: used for synchronized creation/deduplication of objects such as `LoadObject`.

Risks: classic double-checked locking pattern is implemented manually; correctness depends on ITEM compare/create behavior and the lock wrapper. No lock guard abstraction. Bucket chains are not freed with payload deletion in destructor/reset; it assumes `items` or other owners manage object lifetimes. `CMP_PATH`/`CMP_RUNTIMEPATH`/`CMP_CHKSUM` come from elsewhere and are part of an implicit protocol.

Study notes: this is an interning table, not a general map. The ITEM interface requirements are essential to understand before reuse.

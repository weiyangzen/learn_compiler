# Research: sources/gcc/libcpp/symtab.cc

## Purpose
`symtab.cc` implements libcpp’s specialized identifier hash table. It replaces the generic libiberty hashtable with a version tuned for preprocessor identifiers, including embedded string storage, double hashing, purge support, state reload, and allocation statistics reporting.

## Important APIs/data structures
- `calc_hash(const unsigned char *str, size_t len)`: computes the libcpp identifier hash using `HT_HASHSTEP`/`HT_HASHFINISH`.
- `cpp_hash_table`: opaque table type from `symtab.h`; this file populates fields such as `entries`, `nslots`, `nelements`, `entries_owned`, `stack`, `searches`, and `collisions`.
- `DELETED`: tombstone marker used by open addressing.
- Core APIs: `ht_create`, `ht_destroy`, `ht_lookup`, `ht_lookup_with_hash`, `ht_forall`, `ht_purge`, `ht_load`, `ht_dump_statistics`.
- Internal helpers: `ht_expand` for rehashing on load-factor growth and `approx_sqrt` for statistical output.

## Control flow
`ht_create` allocates a power-of-two slot array and an obstack for string storage. `ht_lookup` computes a hash and delegates to `ht_lookup_with_hash`, which probes using double hashing, remembers the first tombstone, returns an existing matching node when found, or allocates and inserts a new node when allowed. After insertion, it grows the table once the load factor reaches 75%.

Traversal-oriented consumers call `ht_forall` to visit live nodes or `ht_purge` to mark callback-selected nodes as tombstones. `ht_load` replaces the table’s slot array wholesale, supporting state restoration from elsewhere. `ht_dump_statistics` computes occupancy, bytes, collision rates, and approximate length variance and prints the report to `stderr`.

## Dependencies
- Internal headers: `config.h`, `system.h`, `symtab.h`.
- Uses GCC/libiberty allocation helpers and obstacks through macros such as `XCNEW`, `XCNEWVEC`, and `obstack_copy0`.
- Depends on `hashnode` layout and macros like `HT_LEN`, `HT_STR`, `HT_HASHSTEP`, and `HT_HASHFINISH` from `symtab.h`.

## Integration points
- This is the backing store for preprocessor identifiers looked up throughout libcpp, including macros, keywords, and poisoned identifiers.
- `pch.cc` can reload slot arrays via `ht_load`, so this table’s ownership and slot-layout rules matter for serialized state restore.
- Callback traversal via `ht_forall` underpins higher-level passes such as macro serialization and diagnostics.

## Risks
- Tombstones from `ht_purge` are never compacted except indirectly through expansion or explicit reload, so purge-heavy workloads can degrade probe performance.
- The implementation assumes callers provide compatible `alloc_node` and optional `alloc_subobject` hooks; malformed hooks would corrupt table invariants.
- `approx_sqrt` is only for reporting, but `ht_dump_statistics` divides by `nelts`/`searches` without guarding zero-element or zero-search cases beyond practical expectations.
- `ht_load` can swap in externally allocated slot arrays and ownership flags; misuse would create double-free or leak hazards.

## Test/build signals
- Build signal is successful compilation against `symtab.h` and `system.h`.
- Behavioral signals include stable identifier lookup/insert semantics, acceptable collision statistics, correct deletion behavior via tombstones, and successful rehash on expansion.
- `ht_dump_statistics` provides a manual debugging signal for slot usage, collision rate, average identifier size, and overhead.

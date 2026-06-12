# Research: sources/gcc/gcc/hash-table.h

## Purpose
Defines GCC's generic open-addressed hash table template. This is the storage and probing engine underneath `hash_map` and `hash_set`, with support for custom descriptors, lazy allocation, GC/PCH walking, mem-stat accounting, and optional hash/equality sanitization.

## Important APIs/data structures
- `xcallocator<Type>`: default allocator abstraction.
- `prime_ent`, `prime_tab`, `hash_table_higher_prime_index`, `mul_mod`, `hash_table_mod1`, `hash_table_mod2`: sizing and double-hash probe support.
- `hash_table<Descriptor, Lazy, Allocator>`: main template with constructors, destructor, `create_ggc`, `find_with_hash`, `find_slot_with_hash`, `remove_elt_with_hash`, `clear_slot`, `traverse_noresize`, `traverse`, `empty`, `expand`, `begin`, `end`.
- Internal state: `m_entries`, `m_size`, `m_n_elements`, `m_n_deleted`, `m_searches`, `m_collisions`, `m_size_prime_index`, `m_ggc`, `m_sanitize_eq_and_hash`.
- Iteration helpers and GC/PCH functions: `gt_ggc_mx`, `gt_pch_nx`, `gt_cleare_cache`, `hashtab_entry_note_pointers`.

## Control flow
Construction picks a prime-sized table and optionally defers allocation in lazy mode. Lookups use double hashing: primary probe from `hash_table_mod1`, secondary step from `hash_table_mod2`. Insert probes track the first deleted slot for reuse, trigger `expand` near 75% occupancy, and maintain `m_n_elements`/`m_n_deleted`. `expand` reallocates, rehashes live entries via move construction, and drops deleted slots. `empty_slow` destroys live entries and may downsize before resetting sentinels. Optional `verify` scans up to `hash_table_sanitize_eq_limit` slots to catch descriptor hash/equality mismatches.

## Dependencies
- Includes `statistics.h`, `ggc.h`, `vec.h`, `hashtab.h`, `inchash.h`, `mem-stats-traits.h`, `hash-traits.h`, `hash-map-traits.h`, and later `mem-stats.h` and `hash-map.h`.
- Uses GCC allocation, GC, PCH, mem-stat, and checking infrastructure.

## Integration points
- Core backend for `hash_map` and `hash_set`.
- Descriptor contracts tie it to `hash-traits.h` and custom pass-defined descriptors.
- GC/PCH walking allows tables to live in GCC-managed heaps and survive precompiled-header serialization.
- Statistics hooks feed hash table allocation telemetry into GCC's global mem-usage reporting.

## Risks
- Descriptor correctness is critical; wrong `hash`, `equal`, sentinel, or `remove` implementations can corrupt the table or violate lifetime rules.
- Insertion is a two-phase protocol in checking builds (`find_slot_with_hash` then initialize slot); leaving a checked insert slot empty trips `check_complete_insertion`.
- Lazy mode adds a `NULL`-storage state that callers and debugging code must understand.
- `vec_free_hash_base::remove` in traits code is a notable downstream hazard because lifetime bugs there surface here during destruction or rehash.

## Test/build signals
- Indirectly covered by `hash-map-tests.cc` and `hash-set-tests.cc`, including explicit expansion/lifetime checks.
- `CHECKING_P` builds enable `verify` and insertion-state assertions.
- Mem-stat builds exercise registration and per-origin accounting.

# Research: sources/gcc/gcc/hash-traits.h

## Purpose
Provides the descriptor and helper trait building blocks used by GCC's hash containers. It standardizes hashing, equality, sentinel encoding, removal policy, and GC/PCH behavior for common value categories such as integers, pointers, strings, pairs, and vectors.

## Important APIs/data structures
- Removal helpers: `typed_free_remove`, `typed_const_free_remove`, `typed_delete_remove`, `typed_noop_remove`.
- Integer traits: `int_hash_base`, `int_hash<Type, Empty, Deleted>`.
- Pointer/string traits: `pointer_hash`, `string_hash`, `nofree_ptr_hash`, `free_ptr_hash`, `delete_ptr_hash`, `ggc_ptr_hash`, `ggc_cache_ptr_hash`, `free_string_hash`, `nofree_string_hash`.
- GC-aware helpers: `ggc_remove`, `ggc_cache_remove`.
- Composite traits: `pair_hash`, `vec_hash_base`, `vec_free_hash_base`.
- `default_hash_traits<T>` and pointer specialization `default_hash_traits<T *>`.

## Control flow
Everything is inline or trivially templated. Traits answer four main questions for the containers: how to hash, how to compare, how to represent empty/deleted slots, and how to tear down or mark live entries. Composite traits delegate those decisions recursively to element traits, while GC-aware traits override marking behavior for strong vs cache-like references.

## Dependencies
- Uses C allocation/deallocation (`free`, `delete`), GCC hashing helpers like `htab_hash_string` and `iterative_hash_hashval_t`, `inchash::hash`, vectors, and GC APIs such as `gt_ggc_mx`, `gt_pch_nx`, and `ggc_marked_p`.

## Integration points
- Foundation layer for `hash_table`, `hash_map`, and `hash_set`.
- Default traits make pointer keys/elements GC-aware by default, which matters throughout GCC's GGC-managed object graph.
- Composite traits allow passes to hash compound structures without reimplementing sentinel and lifecycle rules.

## Risks
- Sentinel-based traits require spare values; using `int_hash` with real data that can equal `Empty` or `Deleted` is invalid.
- `pointer_hash::hash` is intentionally weak (`pointer >> 3`) for compatibility, so collision behavior depends on caller usage and table size.
- `vec_free_hash_base::remove` iterates elements and calls `Type::remove (x)` instead of `Type::remove (value)`; if present in upstream source exactly as written, that is a suspicious lifetime bug worth attention.
- Default pointer traits are GC-oriented, not `delete`/`free` oriented, so callers must choose explicit traits for ownership-releasing containers.

## Test/build signals
- No direct selftests in this file.
- Behavior is exercised transitively by the hash map/set selftests and by widespread compilation of descriptor instantiations across GCC.

# Research: sources/gcc/gcc/hash-set.h

## Purpose
Implements GCC's type-safe hash set wrapper over `hash_table`, exposing set-style APIs while preserving support for custom descriptors, lazy allocation, and GCC GC integration.

## Important APIs/data structures
- `hash_set<KeyId, bool Lazy, Traits>`: main container template.
- Key methods: constructor, `create_ggc`, `add`, `contains`, `remove`, `traverse`, `elements`, `empty`, `is_empty`, `begin`, `end`.
- Nested `iterator` wraps `hash_table<Traits, Lazy>::iterator`.
- Debug helpers: `debug_helper`, `DEFINE_DEBUG_HASH_SET`.
- GC/PCH hooks: `gt_ggc_mx`, `gt_pch_nx`.

## Control flow
`add` probes with `find_slot_with_hash`; if the slot is empty it placement-news the key and returns `false`, otherwise it leaves the existing element in place and returns `true`. `contains` either does a simple slot probe in lazy mode or a `find_with_hash` lookup in eager mode. Traversal and iteration forward directly to the underlying `hash_table`.

## Dependencies
- Depends on `hash_table`, `default_hash_traits`, GCC GC allocation helpers, and `debug_slim`.
- Uses mem-stats origins and checking assertions through the underlying table.

## Integration points
- Standard set container for GCC passes that need uniqued elements without associated values.
- The `Lazy` parameter is important for cases where empty sets are common and allocation should be deferred.
- Debug helper macros provide GDB-friendly inspection hooks for specific instantiated set types.

## Risks
- `contains` has two code paths depending on `Lazy`; callers debugging behavior must account for `NULL` table storage in lazy mode.
- Like `hash_map`, correctness depends on trait implementations accurately providing sentinel, hash, equality, and destruction behavior.
- Iterator dereference returns `Key` by value, not reference, which can matter for large or nontrivial key types.

## Test/build signals
- Covered by `hash-set-tests.cc`.
- Template instantiation and `gcc_checking_assert` catch common trait mistakes during checking builds.

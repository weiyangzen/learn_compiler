# Research: sources/gcc/gcc/hash-map.h

## Purpose
Implements GCC's type-safe hash map wrapper on top of `hash_table`, adding key/value entry layout, higher-level map operations, iterator support, and GC/PCH integration for GCC-managed memory.

## Important APIs/data structures
- `hash_map<KeyId, Value, Traits>`: main container.
- Internal `hash_entry` stores `m_key` and `m_value` and supplies the descriptor API expected by `hash_table`.
- Core methods: constructors, `create_ggc`, `put`, `get`, `get_or_insert`, `remove`, `traverse`, `elements`, `empty`, `is_empty`, `begin`, `end`.
- Helper enum/functions: `hm_alloc`, `hash_map_maybe_create`, `hash_map_safe_get`, `hash_map_safe_get_or_insert`, `hash_map_safe_put`.
- GC/PCH hooks: `gt_ggc_mx`, `gt_pch_nx`, `gt_cleare_cache`.

## Control flow
`put` probes with `find_slot_with_hash`; if the slot is empty it writes the key and placement-news the value, otherwise it overwrites the existing value. `get` uses `find_with_hash` and returns `NULL` on an empty sentinel. `get_or_insert` follows the same probe path but default-constructs a value for new keys. Iteration is delegated to the underlying `hash_table<hash_entry>` iterator and exposed as key/value reference pairs.

## Dependencies
- Depends on `hash_table.h`, `hash-map-traits.h`, and GCC GC/PCH helpers such as `gt_ggc_mx`, `gt_pch_nx`, `ggc_alloc`, and `ggc_marked_p`.
- Uses `GATHER_STATISTICS`, mem-stats origins, and checking assertions.

## Integration points
- Serves as the standard associative container throughout GCC middle-end and back-end code.
- Works with trait families from `hash-traits.h` and `hash-map-traits.h`.
- GC-aware creation via `create_ggc` and cache cleanup via `gt_cleare_cache` let passes store maps in garbage-collected state.

## Risks
- The map is copy-constructible but intentionally non-assignable; callers expecting STL-like assignment semantics will fail.
- Correct behavior depends on traits correctly distinguishing empty, deleted, and live entries.
- `put` assigns `e->m_key = k` rather than placement-newing the key, so trait/key combinations rely on the slot storage semantics established by `hash_table`.
- GC/PCH support has specialized helper overloads; extending entry field types incorrectly can break persistence or marking.

## Test/build signals
- Covered by `hash-map-tests.cc`.
- Checking builds validate sentinel invariants through `gcc_checking_assert` and optional hash/equality sanitization in the underlying table.

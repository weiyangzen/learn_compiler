# Research: sources/gcc/gcc/objc/objc-map.h

## Purpose
`objc-map.h` defines a small, fast hash map used by the Objective-C frontend to map GCC identifier trees to arbitrary tree values. The implementation is intentionally mostly inline so lookups, insertions, and iteration can compile down to tight loops inside the frontend.

## Important APIs/data structures
- Private backing struct `objc_map_private` with:
  - `number_of_slots`, `mask`
  - `number_of_non_empty_slots`
  - `max_number_of_non_empty_slots`
  - `maximum_load_factor`
  - `slots` and `values` arrays, both GC-managed
- Public handle type: `typedef struct objc_map_private *objc_map_t`.
- Allocation/tuning APIs:
  - `objc_map_alloc_ggc(size_t initial_capacity)`
  - `objc_map_set_maximum_load_factor`
  - `objc_map_maximum_load_factor`
- Lookup/update APIs:
  - `objc_map_get`
  - `objc_map_put`
  - sentinel values `OBJC_MAP_PRIVATE_EMPTY_SLOT` and `OBJC_MAP_NOT_FOUND`
- Iteration API:
  - `objc_map_iterator_t`
  - `objc_map_iterator_initialize`
  - `objc_map_iterator_move_to_next`
  - `objc_map_iterator_current_key`
  - `objc_map_iterator_current_value`

## Control flow
- `objc_map_get()` hashes an identifier with `IDENTIFIER_HASH_VALUE`, probes starting at `hash & mask`, and uses increasing-step probing until it finds the key or an empty slot.
- `objc_map_put()` grows the table first if the cached load limit is reached, then performs the same probe sequence to either insert a new key/value pair or replace an existing value.
- Iteration is linear over the slot array: initialize index to zero, advance until a non-empty slot is found, and then read key/value at `i - 1`.

## Dependencies
- GCC `tree` identifiers are both keys and values.
- Depends on a resize helper `objc_map_private_grow()` implemented in `objc-map.cc`.
- Uses GCC GC annotations (`GTY`) for map storage.

## Integration points
- Included by `objc-map.cc`, which implements allocation and resizing.
- Designed for Objective-C frontend data structures that need identifier-to-tree lookup without pulling in a more general map abstraction.
- Uses GCC identifier hashing directly, so callers must pass identifier trees rather than arbitrary trees.

## Risks
- The API permits `NULL` as a stored value, so callers must correctly distinguish `NULL` from `OBJC_MAP_NOT_FOUND`.
- No deletion support exists, which simplifies probing logic but limits use cases.
- The implementation exposes private layout in the header to enable inlining, so structural changes ripple into all includers.
- Iterator misuse is explicitly undefined and can crash because current-key/current-value assume a successful prior advance.

## Test/build signals
- No tests are included here.
- Build signal is successful inlining/compilation in translation units that include the header.
- Correctness depends on the paired `.cc` file’s resize behavior preserving the same probing semantics.

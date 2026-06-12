# Research: sources/gcc/include/hashtab.h

## Purpose
This header declares a generic expandable hash table abstraction built around open addressing and customizable hashing, equality, deletion, and allocation hooks. It is a reusable utility layer for GCC-family code that wants pointer-based containers without tying to a specific element type.

## Important APIs/data structures
The hash code type is `hashval_t`. Callback typedefs cover hashing (`htab_hash`), equality (`htab_eq`), deletion (`htab_del`), traversal (`htab_trav`), and allocation/free in both plain and extra-argument variants. `struct htab` exposes implementation fields including function hooks, entry array, table size, element/deleted counts, collision/search statistics, alloc/free hooks, and a prime-table index; `htab_t` is a pointer to this struct. API functions include creators (`htab_create_alloc`, `htab_create_alloc_ex`, `htab_create_typed_alloc`, `htab_create`, `htab_try_create`), hook mutation (`htab_set_functions_ex`), lifecycle (`htab_delete`, `htab_empty`), lookup and insertion-slot acquisition (`htab_find`, `htab_find_slot`, `htab_find_with_hash`, `htab_find_slot_with_hash`), deletion (`htab_clear_slot`, `htab_remove_elt`, `htab_remove_elt_with_hash`), traversal, size/stat accessors, and common hash/equality helpers for pointers and strings.

## Control flow
Users create a table with behavior hooks, then search or request slots with `INSERT` or `NO_INSERT` semantics. The table may expand internally as occupancy rises. Traversal callbacks can inspect slots directly and may clear them. Alternate `*_with_hash` calls let callers reuse precomputed hashes or compare with a different probe object type, as noted in the equality callback comments.

## Dependencies
It includes `ansidecl.h` and depends on standard `size_t` semantics plus whatever allocator functions callers provide. The implementation is elsewhere and must honor the exposed struct layout and sentinel values `HTAB_EMPTY_ENTRY` and `HTAB_DELETED_ENTRY`.

## Integration points
This is core infrastructure for filename maps, symbol tables, caches, and other lookup-heavy compiler utilities. The exposed helper hashes for pointers and strings make it easy to adopt for common key types, while custom allocators let callers tie table storage to specialized memory regions.

## Risks
The structure is described as not needed for normal use yet fully exposed, so callers may improperly rely on internal fields that are "subject to change." Sentinel values reserve `0` and `1`, which is fine for pointer-like entries but can surprise code trying to store those exact marker values. Traversal that mutates slots also raises reentrancy and resizing concerns, partly addressed by the separate `htab_traverse_noresize`.

## Test/build signals
The header documents algorithmic expectations and customization hooks clearly. Good validation would cover insert/find/delete cycles, growth behavior, traversal with and without resizing, collision statistics sanity, string and pointer helper correctness, and allocator-hook paths including failure handling in the `try_create` style APIs.

# Research: sources/gcc/include/splay-tree.h

## Purpose
This header declares a general-purpose splay tree container used in GCC utilities. It provides amortized `O(log n)` access patterns while letting clients supply comparison, allocation, and cleanup policies.

## Important APIs/Data Structures
Keys and values are stored as `uintptr_t`-sized integers via `splay_tree_key` and `splay_tree_value`. `struct splay_tree_node_s` contains `key`, `value`, and left/right child pointers. `struct splay_tree_s` stores the root plus policy callbacks: comparator, key/value deleters, node allocator/deallocator, and allocator context.

Construction APIs are `splay_tree_new`, `splay_tree_new_with_allocator`, and `splay_tree_new_typed_alloc`. Core operations are `splay_tree_insert`, `splay_tree_remove`, `splay_tree_lookup`, `splay_tree_predecessor`, `splay_tree_successor`, `splay_tree_max`, `splay_tree_min`, `splay_tree_foreach`, and `splay_tree_delete`. Helper callbacks include integer/pointer/string comparators and `splay_tree_delete_pointers`.

## Control Flow
Clients create a tree with policy callbacks, insert or remove nodes by key, and query neighbors or extrema as needed. Lookup and update operations implicitly splay around accessed keys in the implementation, which is the mechanism that yields the documented amortized complexity. Destruction and replacement paths invoke the configured cleanup callbacks, so ownership can be transferred into the tree.

## Dependencies
The file depends on `ansidecl.h` and fixed-width integer headers for `uintptr_t`. The actual tree rotation and splaying logic is external to the header.

## Integration Points
This header is a reusable ordered-map/set primitive for compiler analyses, memoization tables, and pointer-keyed registries. The allocator hooks make it suitable for integration with GCC garbage-collected regions or custom memory contexts.

## Risks
Ownership semantics are subtle: if deleter callbacks are provided, `splay_tree_insert` may free replaced keys and values when inserting an equal key. Mis-casting pointers or scalars into `uintptr_t`-sized slots on unsupported hosts would be dangerous, though the header explicitly expects these typedefs to be wide enough. Iteration callbacks can also expose mutation hazards depending on implementation behavior.

## Test/Build Signals
The presence of allocator variants and built-in comparator helpers suggests portability and embedding flexibility are important. Tests should cover replacement cleanup, predecessor/successor edge cases, and compatibility of custom allocators with delete paths.

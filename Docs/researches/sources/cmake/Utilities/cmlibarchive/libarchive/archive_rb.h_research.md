# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_rb.h

## Purpose
Declares libarchive's private intrusive red-black tree API and convenience iteration macros.

## Important APIs/data structures
- `struct archive_rb_node`: two child pointers plus `rb_info` packed parent/color/position metadata.
- `struct archive_rb_tree_ops`: callback pair for node-to-node and node-to-key comparisons.
- `struct archive_rb_tree`: root pointer plus callback table.
- Iteration macros: `ARCHIVE_RB_TREE_MIN`, `MAX`, `NEXT`, `PREV`, and the safe foreach variants.
- Function prototypes for init, insert, lookup, remove, and iterate.

## Control flow
The header itself does not execute logic, but it defines how callers embed nodes in their own records and how traversal macros expand into repeated calls to `__archive_rb_tree_iterate`.

## Dependencies
- Requires `uintptr_t` and other basic types from platform headers.
- Implemented by `archive_rb.c`.

## Integration points
Used by internal modules that need ordered intrusive storage, notably `archive_match.c`. The callback-based comparison interface lets different record types share one balancing implementation.

## Risks
The compare-function contract is easy to get wrong because the sign convention is reversed from some common APIs. Intrusive containers also require careful lifetime management: removing or freeing owner objects without updating the tree will corrupt users.

## Test/build signals
Compilation and invariant/stress tests in the implementation layer are the main signals. Callers should also be tested with the safe iteration macros if they remove nodes during traversal.


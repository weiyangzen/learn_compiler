# Research: sources/gcc/gcc/typed-splay-tree.h

## Purpose
This header implements a type-safe C++ wrapper for a splay tree, replacing the looser `void *` style traditionally used by libiberty. It provides keyed lookup, insertion, deletion, predecessor/successor queries, and in-order traversal while preserving caller-supplied key and value types.

## Important APIs/Data Structures
The main data structure is `template <typename KEY_TYPE, typename VALUE_TYPE> class typed_splay_tree`. Public APIs include the constructor with comparator and optional deleter callbacks, destructor, `lookup`, `predecessor`, `successor`, `insert`, `remove`, `max`, `min`, and `foreach`. Internally it stores `splay_tree_node_s` nodes with `key`, `value`, `left`, `right`, and a temporary `back` link used by non-recursive traversals. Important helpers are `rotate_left`, `rotate_right`, `splay_tree_splay`, `splay_tree_insert`, `splay_tree_remove`, `splay_tree_lookup`, `splay_tree_predecessor`, `splay_tree_successor`, and `splay_tree_delete_helper`.

## Control Flow
The implementation is fully inline in the header. Most operations begin by splaying around the queried key so the accessed node, its predecessor, or its successor becomes the root. `insert` splays first, then either replaces the root value for an equal key or creates a new root with the old tree split to the correct side. `remove` splays the key to the root, deletes it if present, and reconnects left and right subtrees. Traversal and destruction avoid recursion by temporarily reusing `back` as a stack/linked-list pointer, which prevents stack blowups on degenerate trees.

## Dependencies
The template assumes `NULL`, `new`, and basic GCC utility macros are already available via surrounding includes such as `system.h`. It also depends on a caller-supplied total ordering function and optional deleters for keys and values.

## Integration Points
This container is a utility building block for GCC subsystems that want a typed associative tree without depending directly on libiberty's raw API. Because the implementation is header-only, all users instantiate it in place and pick their own key/value semantics through the comparator and deleters.

## Risks
The implementation preserves libiberty-like conventions such as returning `0` from `node_to_value` when lookups fail, which only works naturally when `VALUE_TYPE` can represent zero as a null-like value. Non-recursive traversal mutates each node's `back` field temporarily, so concurrent traversal assumptions would be invalid. The remove path deletes only the value, not the key, for the removed root, unlike full-tree destruction; that asymmetry must match caller ownership expectations.

## Test/Build Signals
Behavior is exercised by the selftests in `typed-splay-tree.cc`. Because this is a template header, a large share of validation is compile-time: incorrect generic assumptions or signature mismatches surface when instantiated by client code. Runtime regressions would show up as failed selftests, traversal misordering, or memory ownership bugs.

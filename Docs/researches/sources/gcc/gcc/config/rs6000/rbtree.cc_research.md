# Research: sources/gcc/gcc/config/rs6000/rbtree.cc

## Purpose
This file implements a minimal red-black tree over strings for rs6000 builtin-generation tooling. It supports initialization, insertion, membership queries, inorder dumping, and inorder callbacks, but intentionally does not implement deletion.

## Important APIs/data structures
- Core structs are declared in `rbtree.h`: `rbt_string_node` and `rbt_strings`.
- Public functions:
  - `rbt_new(struct rbt_strings *)`,
  - `rbt_insert(struct rbt_strings *, char *)`,
  - `rbt_find(struct rbt_strings *, char *)`,
  - `rbt_dump(struct rbt_strings *, struct rbt_string_node *)`,
  - `rbt_inorder_callback(struct rbt_strings *, struct rbt_string_node *, void (*)(char *))`.
- Internal helpers:
  - `rbt_create_node`,
  - `rbt_left_rotate`,
  - `rbt_right_rotate`.

## Control flow
`rbt_new` allocates the black sentinel `rbt_nil` and uses it as the initial root. `rbt_insert` performs a normal BST search with `strcmp`, rejects duplicates, inserts a new red leaf, then runs the standard red-black fix-up loop:
- if parent and uncle/aunt are red, recolor and move upward,
- otherwise rotate and recolor depending on whether the inserted node is an inner or outer child.
`rbt_find` is a plain BST search. `rbt_dump` and `rbt_inorder_callback` recurse inorder over non-sentinel nodes.

## Dependencies
- Includes `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<assert.h>`, and `rbtree.h`.
- Uses heap allocation but never frees nodes; that is acceptable for short-lived generator tools.

## Integration points
- Intended for `rs6000-gen-builtins.cc` style tooling, not the runtime compiler backend.
- Provides a small utility container for tracking unique strings during builtin-generation passes.

## Risks
- Memory is only allocated, never reclaimed; long-running use would leak.
- `rbt_new` initializes only `color` on the sentinel, so callers must rely on the code's sentinel discipline rather than fully initialized fields.
- The implementation assumes inserted strings remain valid for the tree's lifetime because it stores raw `char *` pointers without copying.

## Test/build signals
- Useful tests include insertion order permutations, duplicate rejection, inorder traversal ordering, and balancing invariants after many inserts.
- Assertions in rotate helpers are a lightweight internal correctness signal during development builds.

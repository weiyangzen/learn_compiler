# Research: sources/gcc/gcc/config/rs6000/rbtree.h

## Purpose
This header declares a small red-black tree API over strings for rs6000 builtin-generation support code.

## Important APIs/data structures
- `enum rbt_color { RBT_BLACK, RBT_RED }`.
- `struct rbt_string_node` contains:
  - `char *str`,
  - child pointers `left` and `right`,
  - parent pointer `par`,
  - node color.
- `struct rbt_strings` contains:
  - `rbt_nil`, the shared sentinel node,
  - `rbt_root`, the current root.
- Public API declarations:
  - `rbt_new`,
  - `rbt_insert`,
  - `rbt_find`,
  - `rbt_dump`,
  - `rbt_inorder_callback`.

## Control flow
The header itself has no executable control flow. Its design implies a sentinel-based red-black tree model where all missing children point at `rbt_nil`, and the sentinel also serves as the parent of the root.

## Dependencies
- Pure C declarations with no standard-library includes in the header itself.
- Implemented by `rbtree.cc`.

## Integration points
- Meant for generator/support code in the rs6000 configuration area, not for the target runtime ABI.
- The callback traversal API is the main extension point for clients that need ordered iteration over stored strings.

## Risks
- The API does not document ownership of `char *str`; callers must infer from the implementation that strings are not copied.
- Absence of deletion or destruction APIs is acceptable for short-lived tools but limits reuse.
- Because the sentinel structure is public, accidental client mutation could violate invariants.

## Test/build signals
- Header-level validation is mostly compile/link success against `rbtree.cc`.
- API tests should verify sentinel initialization, ordered traversal, and duplicate behavior through the public functions.

# Research: sources/gcc/gcc/tree-iterator.cc

## Purpose
`tree-iterator.cc` implements mutable statement-list utilities for GCC `tree` nodes, covering allocation, caching, insertion, removal, list splitting, and helpers that extract the first, last, or only meaningful expression from nested `STATEMENT_LIST` and `COMPOUND_EXPR` structures. It is a low-level utility layer used during GENERIC/GIMPLE statement-list construction and cleanup.

## Important APIs and Data Structures
The file manages `STATEMENT_LIST` nodes and `tree_statement_list_node` links. It keeps a GC-managed cache, `stmt_list_cache`, so empty list nodes can be recycled instead of repeatedly allocated and freed.

Exported functions include:
- `alloc_stmt_list` / `free_stmt_list` for list-node lifecycle.
- `append_to_statement_list` and `append_to_statement_list_force` for normalized append operations.
- `tsi_link_before`, `tsi_link_after`, `tsi_delink`, and `tsi_split_stmt_list` for iterator-driven structural edits.
- `expr_first`, `expr_last`, and `expr_single` for querying canonical expressions while ignoring `DEBUG_BEGIN_STMT`.

Internally, `append_to_statement_list_1` normalizes a null or non-list target into a `STATEMENT_LIST` and then appends via iterator operations.

## Control Flow
The main flows are straightforward but mutation-heavy:
1. `alloc_stmt_list` first tries to pop a recycled node from `stmt_list_cache`; otherwise it allocates a new `STATEMENT_LIST` node and sets `TREE_TYPE` to `void_type_node`.
2. Append operations normalize the destination list and then call `tsi_link_after` to splice a single stmt or another `STATEMENT_LIST` at the tail.
3. `tsi_link_before` and `tsi_link_after` accept either a single statement or a whole list. If given a list, they detach its head/tail nodes, free the empty list container back to the cache, and splice the node chain into the target container.
4. `tsi_delink` updates neighboring `prev`/`next` pointers, updates list head/tail, and clears `TREE_SIDE_EFFECTS` when the last stmt is removed.
5. `tsi_split_stmt_list` keeps everything up to the iterator in the original list and moves later statements into a fresh list, returning an empty stmt if the split point is already at the end.
6. `expr_first`, `expr_last`, and `expr_single` recursively skip debug markers and nested statement lists to expose the semantically relevant expression.

## Dependencies
The file depends on core tree facilities from `tree.h` and the iterator declarations in `tree-iterator.h`. It also uses GCC garbage-collected allocation (`ggc_alloc`) and the generated GTY support include `gt-tree-iterator.h`, which is the build-system signal that these cached/list nodes participate in GCC's GC metadata system.

## Integration Points
This code underpins any part of the front end or gimplifier that manipulates tree statement sequences abstractly rather than by directly editing list links. `append_to_statement_list` is specifically tuned for gimplification behavior by ignoring side-effect-free expressions unless forced. The expression helpers also normalize debug/no-debug variations so later code can reason about structurally equivalent trees.

## Risks
The implementation assumes callers maintain list invariants. Passing the container list to `tsi_link_before/after` would create loops and is guarded with assertions. Side-effect handling is subtle: ordinary append drops effect-free expressions while the `_force` variant does not, so using the wrong API can silently lose trees. The expression helpers intentionally ignore `DEBUG_BEGIN_STMT`; callers that need exact source/debug structure should not treat them as lossless traversals.

## Test and Build Signals
There are no dedicated pass objects here; correctness is signaled by assertions, GC integration via `gt-tree-iterator.h`, and broad reuse during gimplification and tree manipulation. Because this is shared infrastructure, regressions would likely appear as malformed statement lists, missing side effects, or debug-info drift in higher-level compiler tests rather than in file-local tests.

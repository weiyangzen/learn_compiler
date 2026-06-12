# Research: sources/gcc/gcc/tree-iterator.h

## Purpose
`tree-iterator.h` defines the public iterator abstraction for GCC `STATEMENT_LIST` trees. It gives callers a stable API for traversing and editing tree statement sequences without depending on direct list-node layout everywhere in the codebase.

## Important APIs and Data Structures
The central type is `tree_stmt_iterator`, which stores a pointer to the current `tree_statement_list_node` plus the owning `tree` container. It provides equality, increment/decrement, dereference, and postfix/prefix operators so it behaves like a conventional bidirectional iterator.

The header also defines:
- `tsi_start`, `tsi_last`, `tsi_end_p`, `tsi_one_before_end_p`, `tsi_next`, `tsi_prev`, `tsi_stmt_ptr`, and `tsi_stmt` for traversal.
- `tsi_range`, a small adapter that makes statement lists usable in range-for loops.
- `enum tsi_iterator_update`, which tells splice operations where the iterator should land after insertion.
- Mutation APIs declared for implementation in the `.cc` file: `tsi_link_before`, `tsi_link_after`, `tsi_delink`, and `tsi_split_stmt_list`.
- Allocation/query helpers: `alloc_stmt_list`, `free_stmt_list`, `append_to_statement_list`, `append_to_statement_list_force`, `expr_first`, `expr_last`, and `expr_single`.

## Control Flow
Most of the file is inline glue rather than complex flow. Typical usage is:
1. Create an iterator with `tsi_start` or `tsi_last`.
2. Traverse with `tsi_next`/`tsi_prev` or C++ operator overloads until `tsi_end_p`.
3. Mutate the list through `tsi_link_before`, `tsi_link_after`, or `tsi_delink`, passing a `tsi_iterator_update` mode so post-edit traversal remains well defined.
4. Use `tsi_range` for read-only or simple iteration patterns.

The update-mode enum is the key behavioral contract: it lets callers choose whether the iterator should remain on the same logical stmt, move to the new stmt, or stay positioned for repeated linking in the same direction.

## Dependencies
The header depends on core `tree` definitions and macros like `STATEMENT_LIST_HEAD`/`TAIL`. It deliberately keeps most behavior inline for tiny traversal operations while delegating structural mutation and allocation details to `tree-iterator.cc`.

## Integration Points
This header is the interface used by tree/gimplifier code that wants abstract statement-sequence manipulation. The `tsi_range` adapter is especially notable because it smooths C++-style iteration over a legacy tree data structure. The allocation and expression helper declarations indicate that callers often combine traversal with normalization of statement-list forms.

## Risks
The iterator is only valid while the underlying list structure remains coherent. Because the type exposes raw mutation semantics over intrusive list nodes, stale iterators or incorrect update-mode choices can lead to skipped or repeated statements. The abstraction also depends on the caller understanding that a `tree` may be either a `STATEMENT_LIST` or a bare expression, which is why the associated helper APIs exist.

## Test and Build Signals
This header is infrastructure rather than a pass. Build signals come from its inlining and its dependency on `tree-iterator.cc`/GC support for full behavior. Compiler regressions involving list traversal, statement insertion order, or iterator invalidation would surface in broader front-end and gimplification tests rather than isolated tests owned by this file.

# Research: sources/gcc/gcc/lists.cc

## Purpose
`lists.cc` manages cached RTL list nodes for `INSN_LIST` and `EXPR_LIST`, reducing allocation churn in older, heavily exercised RTL paths. It provides allocation, free-list recycling, removal, copy, and concatenation helpers for list-shaped RTL metadata.

## Important APIs/data structures
- `unused_insn_list` and `unused_expr_list` are the global free lists for reusable nodes.
- `free_list(...)`, `find_list_elem(...)`, and `remove_list_node(...)` are the internal primitives for list manipulation.
- Exported helpers include `alloc_INSN_LIST`, `alloc_EXPR_LIST`, `free_EXPR_LIST_list`, `free_INSN_LIST_list`, `copy_INSN_LIST`, `concat_INSN_LIST`, `free_EXPR_LIST_node`, `free_INSN_LIST_node`, `remove_free_INSN_LIST_elem`, `remove_free_INSN_LIST_node`, and `remove_free_EXPR_LIST_node`.
- The implementation relies on `rtx`, `rtx_insn_list`, and `rtx_expr_list` plus RTL access macros like `XEXP`, `GET_CODE`, and `PUT_REG_NOTE_KIND`.

## Control flow
Allocation paths first try the corresponding free list; if a cached node exists, the node is repopulated in place, otherwise the code falls back to `gen_rtx_INSN_LIST` or `gen_rtx_EXPR_LIST`. Free paths append whole chains or single nodes back to the appropriate free list. Copy/concat helpers iterate linear chains and rebuild them with the allocation helpers so recycled nodes participate automatically.

## Dependencies
- GCC core/RTL headers: `config.h`, `system.h`, `coretypes.h`, `tm.h`, `rtl.h`.
- GTY support via `gt-lists.h` for garbage-collector metadata integration.

## Integration points
- Used by RTL expansion and analysis code that creates and discards `INSN_LIST`/`EXPR_LIST` structures frequently.
- The free lists are global process state, so they integrate with GCC’s garbage-collected RTL world rather than per-pass allocators.

## Risks
- The helpers assume homogeneous list types; `free_list` explicitly warns it should only receive one node kind.
- `find_list_elem` assumes the target element exists and will walk until it does; misuse would dereference invalid structure.
- Global recycled state is efficient but makes invariants subtle if future code ever changes list node ownership expectations.

## Test/build signals
- `gcc_assert` checks verify expected node kinds in critical paths.
- Build failures are unlikely unless RTL node definitions/macros change.
- Functional validation is indirect: passes using RTL note lists should preserve structure and avoid leaks/corruption under bootstrap and regression tests.

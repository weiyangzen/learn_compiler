# Research: sources/gcc/gcc/m2/gm2-gcc/m2tree.cc

## Purpose
`m2tree.cc` is a small utility layer for common GCC tree predicates and normalization steps used throughout gm2-gcc.

## Important APIs/data structures
- Predicates:
  - `m2tree_is_var`
  - `m2tree_is_array`
  - `m2tree_is_type`
  - `m2tree_IsOrdinal`
  - `m2tree_IsAConstant`
- Normalizers:
  - `m2tree_skip_type_decl`
  - `m2tree_skip_const_decl`
  - `m2tree_skip_reference_type`
- Debug helper:
  - `m2tree_debug_tree`
- No module-local state is defined.

## Control flow
- Predicates are direct wrappers around GCC tree codes/macros.
- `m2tree_skip_type_decl` recursively strips nested `TYPE_DECL` wrappers and preserves `error_mark_node` / `NULL_TREE`.
- `m2tree_skip_const_decl` unwraps `CONST_DECL` to `DECL_INITIAL`.
- `m2tree_skip_reference_type` recursively strips both `REFERENCE_TYPE` and `POINTER_TYPE`.
- `m2tree_IsAConstant` accepts integer, real, complex, string, and constructor nodes as constants.

## Dependencies
- Depends only on GCC tree internals from `gcc-consolidation.h` and `../m2-tree.h`.

## Integration points
- Used broadly by `m2type.cc`, `m2statement.cc`, `m2treelib.cc`, and `m2pp.cc` to normalize or classify trees before further lowering/printing.
- Provides a stable gm2-owned abstraction over repeated `TREE_CODE` checks.

## Risks
- `m2tree_skip_reference_type` strips pointers as well as references, which is stronger than the name may suggest and can surprise callers.
- `m2tree_IsAConstant` is a policy decision rather than a GCC primitive; future tree kinds may need explicit inclusion.
- The file is intentionally thin, so any GCC API change in underlying macros immediately surfaces here.

## Test/build signals
- Build signal is successful compilation against GCC tree APIs.
- Runtime signal is indirect through correct tree classification and normalization in downstream modules.

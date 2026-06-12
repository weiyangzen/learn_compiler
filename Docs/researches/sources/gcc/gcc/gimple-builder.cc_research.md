# Research: sources/gcc/gcc/gimple-builder.cc

## Purpose
This file implements a small legacy helper API for constructing simple GIMPLE assignment statements and cast statements. It reduces boilerplate around creating SSA temporaries and building `gimple_assign` nodes from tree operands or from the LHS of existing assignments.

## Important APIs/Data Structures
- `get_expr_type(enum tree_code, tree)`: infers RHS result type, returning `boolean_type_node` for comparisons and otherwise `TREE_TYPE(op)`.
- `build_assign(...)`: overloaded helpers for:
  - tree plus integer constant,
  - tree/tree,
  - gimple/tree,
  - tree/gimple,
  - gimple/gimple.
- `build_type_cast(tree to_type, tree op, tree lhs)` and overload taking `gimple *`.
- Core GCC IR constructors used internally:
  - `make_ssa_name`
  - `build_int_cst`
  - `gimple_build_assign`
  - `gimple_assign_lhs`

## Control Flow
Each overload normalizes operands to plain `tree` values. If the caller does not provide an `lhs`, the helper allocates a fresh SSA name of the inferred type. It then delegates to `gimple_build_assign` with the requested `tree_code` or `NOP_EXPR`. The `gimple *` overloads are thin adapters that read `gimple_assign_lhs` from the supplied statement and forward to the tree-based implementation.

## Dependencies
- Uses core tree/GIMPLE definitions from `tree.h` and `gimple.h`.
- Needs SSA temporary creation from `tree-ssanames.h`.
- Pulls `boolean_type_node` and constant building support from the middle-end tree infrastructure.

## Integration Points
- Intended for callers that want quick high-level GIMPLE statement construction without hand-allocating temporaries.
- The header explicitly marks the API as legacy, so newer GCC code is expected to prefer more direct or modern builder patterns.
- Operates only on assignment-style statements; it is not a general GIMPLE construction framework.

## Risks
- The helpers infer result type from the first operand for most expressions, which is convenient but easy to misuse if operands require more careful type selection.
- `build_type_cast` creates a `NOP_EXPR`; callers needing value-changing or narrowing conversions must ensure this matches intended semantics.
- Overloads accepting `gimple *` assume those statements are assignments with meaningful LHS values.

## Test/Build Signals
- This file is small and compile-time breakage is the main signal if tree/GIMPLE builder interfaces shift.
- Regression tests that build optimization-generated assignments or casts are the practical runtime signal, especially where comparison results must be boolean SSA names.
- Because the API is legacy, churn risk is more about interface drift than complex algorithmic behavior.

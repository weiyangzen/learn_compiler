# Research: sources/gcc/gcc/m2/gm2-gcc/m2treelib.cc

## Purpose
`m2treelib.cc` is a low-level GCC tree helper library for gm2-gcc. It centralizes generic call construction, assignment-expression construction, bit-test branching, set-field access helpers, and generic statement creation.

## Important APIs/data structures
- Branch/set helpers:
  - `m2treelib_do_jump_if_bit`
  - `m2treelib_get_field_no`
  - `m2treelib_get_set_value`
  - `m2treelib_get_set_address`
  - `m2treelib_get_set_field_lhs`
  - `m2treelib_get_set_field_rhs`
  - `m2treelib_get_set_field_des`
  - `m2treelib_get_set_address_if_var`
- Call helpers:
  - `m2treelib_DoCall`
  - `m2treelib_DoCall0`
  - `m2treelib_DoCall1`
  - `m2treelib_DoCall2`
  - `m2treelib_DoCall3`
- Generic tree builders:
  - `m2treelib_build_modify_expr`
  - `add_stmt`
  - `build_stmt`
  - `m2treelib_nCount`
- Internal `build_modify_expr` is a heavily pruned derivative of GCC/C frontend logic specialized to `NOP_EXPR` assignment.

## Control flow
- `m2treelib_do_jump_if_bit` normalizes operands to word type, builds `word & (1 << bit)`, compares against zero using the supplied tree code, then delegates the branch to `m2statement_IfExprJump`.
- `m2treelib_build_modify_expr` wraps the local `build_modify_expr`, which handles excess-precision nodes, unwidened component refs, folding, and final `MODIFY_EXPR` creation.
- `DoCall*` routines build stack-allocated arg arrays and call GCC’s `build_call_array_loc`.
- Set helpers branch on constant vs variable and lvalue vs rvalue access, using `m2expr_BuildComponentRef`, `m2expr_BuildAddr`, `m2expr_BuildIndirect`, and `m2convert_ToBitset`.
- `build_stmt` is a generic variadic statement constructor modeled after GCC `c-semantics.cc`; it installs operands, location, type, and side-effect bits.

## Dependencies
- Depends on GCC tree internals, statement builders, and Modula-2 expression/type/conversion helpers.
- Directly uses `m2statement`, `m2expr`, `m2convert`, `m2type`, and `m2block`.

## Integration points
- Used by `m2statement.cc` for assignment and field-copy lowering.
- Used by type/set handling in `m2type.cc` and any code needing compact call-tree construction.
- Serves as a gm2-specific compatibility layer over GCC helpers that are otherwise scattered across frontend code.

## Risks
- The local `build_modify_expr` intentionally supports only `NOP_EXPR`; broader callers would trip assertions.
- Set access logic depends on precise caller-supplied `is_const` / `is_lvalue` flags.
- `build_stmt` assumes non-variably-sized nodes and raw operand ordering; misuse would create malformed trees.

## Test/build signals
- Build signal is successful compilation against current GCC internal APIs.
- Runtime signal is correct lowering of set operations, calls, and conditional jumps in downstream generated trees.

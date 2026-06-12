# Research: sources/gcc/gcc/d/d-gimplify.cc

## Purpose
This file implements D-specific gimplification hooks. It adjusts frontend-generated trees into middle-end-friendly forms for assignments, addresses, calls, unsigned right shifts, and bit-field operations while preserving D language semantics such as left-to-right argument evaluation.

## Important APIs/data structures
- `d_gimplify_expr(tree *expr_p, gimple_seq *pre_p, gimple_seq *post_p)`: lang-hook entry point.
- Helpers `empty_modify_p`, `bit_field_ref`, `d_gimplify_modify_expr`, `d_gimplify_addr_expr`, `d_gimplify_call_expr`, `d_gimplify_unsigned_rshift_expr`, `d_gimplify_unary_expr`, `d_gimplify_binary_expr`.
- Uses GCC `gimple_seq` plus predicate helpers like `is_gimple_lvalue`, `gimplify_arg`, and `get_formal_tmp_var`.

## Control flow
`d_gimplify_expr()` dispatches on tree code. Modify/init expressions may drop empty aggregate copies, insert `VIEW_CONVERT_EXPR` for aggregate assignments with nominally different types, or insert explicit conversions for bit-field assignments. Address-of constructors is rewritten through `force_target_expr()` so the operand becomes an lvalue. Call gimplification enforces D's strict left-to-right argument evaluation: it gimplifies the callee first, then each argument except the last, materializing temporaries even for side-effect-free-but-mutable values. Unsigned right shift is lowered by converting the left operand to the corresponding unsigned type before shifting. Unary/binary expressions touching bit-fields get explicit conversions to the surrounding expression type.

## Dependencies
- GCC gimplification interfaces from `gimple-expr.h` and `gimplify.h`.
- D globals and tree helpers from `dmd/globals.h` and `d-tree.h`.

## Integration points
- Registered as `LANG_HOOKS_GIMPLIFY_EXPR` in `d-lang.cc`.
- Operates on trees produced primarily by `d-codegen.cc`.

## Risks
- Argument evaluation order is subtle; weakening this logic would change observable D semantics.
- Aggregate and bit-field conversions inserted here compensate for frontend/backend type-system mismatches; missing conversions can fail late in the optimizer.
- Empty aggregate elision must preserve side effects exactly.

## Test/build signals
- Any D code relying on left-to-right argument evaluation, bit-field arithmetic, unsigned shifts, or empty aggregate copies exercises this file.
- Middle-end acceptance of D-generated trees is the immediate build signal for correct gimplification.

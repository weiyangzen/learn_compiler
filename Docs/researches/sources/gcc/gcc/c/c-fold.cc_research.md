# Research: sources/gcc/gcc/c/c-fold.cc

## Purpose
`c-fold.cc` performs C-frontend-specific full folding of expression trees after initial construction. It goes beyond generic `fold` by preserving C constant-expression rules, suppressing warnings in unevaluated or dead subexpressions, handling initializer-specific folding, and tracking whether an expression still qualifies as a constant expression.

## Important APIs/data structures
- `tree c_fully_fold(tree expr, bool in_init, bool *maybe_const, bool lval)` is the public entry point.
- `static tree c_fully_fold_internal(...)` is the recursive worker that carries constness and lvalue state.
- `static tree c_fold_array_ref(tree type, tree ary, tree index)` handles string-literal indexing in initializers.
- `static void c_disable_warnings(bool)` and `static void c_enable_warnings(bool)` manage `c_inhibit_evaluation_warnings` plus deferred overflow warnings as a stack discipline.
- Key tree-state inputs and outputs:
  - `tree`, `TREE_CODE`, `TREE_OPERAND`, `TREE_TYPE`, `TREE_OVERFLOW_P`
  - `C_MAYBE_CONST_EXPR`, `SAVE_EXPR`, `EXCESS_PRECISION_EXPR`
  - `source_range`, `EXPR_LOCATION`, `EXPR_LOCATION_RANGE`
- Warning/folding helpers from the shared GCC folding layer include `fold`, `fold_build1_loc`, `fold_build2_loc`, `fold_build3_loc`, `fold_build*_initializer_loc`, `overflow_warning`, `warning_at`, `warn_for_div_by_zero`, and `maybe_warn_shift_overflow`.
- `tree fold_for_warn(tree)` is a trivial hook that returns the already-folded tree unchanged for later warning code.

## Control flow
`c_fully_fold` unwraps a top-level `EXCESS_PRECISION_EXPR`, defaults `maybe_const` if omitted, delegates to `c_fully_fold_internal`, reapplies semantic type conversion with `fold_convert_loc` when needed, and merges the recursive `maybe_const_itself` result into the caller-visible `maybe_const`.

`c_fully_fold_internal` is a large recursive dispatcher:
1. Reject non-expression and statement nodes early, except for variables that may be folded to constant initializers when optimization or static-initializer context allows it.
2. Cache source range information for later restoration.
3. Treat variable-length-expression class nodes as non-constant and run plain `fold`.
4. Special-case `C_MAYBE_CONST_EXPR` to preserve front-end constness bookkeeping and optional pre-expression sequencing.
5. Mark assignment-like, comma, `VA_ARG_EXPR`, `TARGET_EXPR`, `BIND_EXPR`, and `OBJ_TYPE_REF` forms as not valid for constant expressions.
6. Dispatch by tree code:
   - `COMPONENT_REF` and `ARRAY_REF` recursively fold operands and rebuild the node, with `ARRAY_REF` additionally calling `c_fold_array_ref` in initializer mode.
   - Binary arithmetic, comparisons, shifts, logic, and `MEM_REF` fold both operands, rebuild, then emit overflow, shift-count, shift-overflow, and divide-by-zero diagnostics when folding exposed a constant hazard.
   - Unary operations fold the operand, preserve lvalue rules, and handle the `offsetof`-like `ADDR_EXPR` pattern via `fold_offsetof`.
   - Short-circuit forms `TRUTH_ANDIF_EXPR`, `TRUTH_ORIF_EXPR`, and `COND_EXPR` disable warnings while descending into statically unused branches and merge constness differently for evaluated versus unevaluated paths.
   - `VEC_COND_EXPR` folds all operands without short-circuiting.
   - `SAVE_EXPR` folds its operand exactly once, caches the result in place, and replaces the whole node with the operand if invariant.
7. At `out:`, strip introduced `NON_LVALUE_EXPR` wrappers, propagate `OPT_Woverflow` suppression if needed, and restore source locations/ranges onto rebuilt nodes.

`c_fold_array_ref` is a targeted helper. It only folds `STRING_CST[INTEGER_CST]` when the string has array type, the index is non-overflowing and fits in host width, and the computed element lies within both the string length and the declared array bound. It returns either an integer constant character or a value reconstructed by `native_interpret_expr`.

## Dependencies
- Frontend/global tree support from `c-tree.h`.
- Generic folding, overflow, and gimplification helpers from the middle end via `function.h`, `gimplify.h`, and transitively included tree/fold infrastructure.
- Target/layout details from `target.h` for interpreting multi-byte character elements.
- Diagnostics text support from `intl.h`.
- Global frontend state such as `c_inhibit_evaluation_warnings`, `optimize`, and `input_location`.

## Integration points
- Called after expression construction to normalize trees before later semantic checks, warning passes, or gimplification.
- Static initializer handling depends on the `in_init` flag and uses initializer-specific builders, so it directly affects what the frontend considers link-time constants.
- Constness tracking through `maybe_const` feeds C constant-expression validation elsewhere in the frontend.
- Warning suppression around short-circuit operators ensures compatibility with parser/semantic code that folds expressions even when some branches are not evaluated.
- `SAVE_EXPR` mutation means later passes can assume its operand was folded exactly once.

## Risks
- The recursion is highly stateful: `maybe_const_operands`, `maybe_const_itself`, `for_int_const`, `lval`, and warning inhibition all interact, so small changes can easily regress standard-conformance edge cases.
- Rebuilding nodes while preserving source ranges, readonly/volatile bits, and side effects is delicate; missing a flag copy can alter diagnostics or optimization behavior.
- The initializer-only special cases, especially string indexing and `offsetof`-like address folding, are intentionally narrower than generic folding and could diverge from middle-end expectations.
- Warning emission is conditioned on whether folding newly exposed constants; that can create mode-dependent diagnostics if earlier stages start folding more aggressively.
- The file mutates `SAVE_EXPR` nodes in place, which is efficient but risky if callers assume immutability or share trees unexpectedly.

## Test/build signals
- There are no file-local selftests; confidence comes from frontend tests that compare folded results and diagnostics across language modes and optimization/initializer contexts.
- Important signals include tests for:
  - constant-expression acceptance/rejection
  - short-circuit suppression of overflow and divide-by-zero warnings
  - shift diagnostics after operand folding
  - string-literal indexing in initializers
  - preservation of lvalue semantics
  - `SAVE_EXPR` behavior in expressions reused across passes
- Successful build requires this file to stay aligned with GCC tree-code enums and folding helper signatures, so API drift in shared fold code would surface quickly at compile time.

# Research: sources/gcc/gcc/cp/expr.cc

## Purpose
`expr.cc` contains small but central C++ front-end expression helpers for constant expansion, use-marking, read tracking, warning-oriented folding, and wrapping expressions in `if consteval` statement-expressions.

## Important APIs/Data Structures
- `cplus_expand_constant(tree cst)`: lowers C++-specific constants, especially `PTRMEM_CST`.
- `mark_use(...)` plus wrappers `mark_rvalue_use`, `mark_lvalue_use`, `mark_lvalue_use_nonread`, `mark_discarded_use`, `mark_type_use`.
- `mark_exp_read(tree exp)`: recursively marks declarations and subexpressions as read for warning analysis.
- `fold_for_warn(tree x)`: folds expressions for diagnostics without triggering unsafe template instantiation behavior.
- `wrap_with_if_consteval(tree expr)`: produces a statement-expression gated by `if consteval`.

## Control Flow
- `cplus_expand_constant` switches on `TREE_CODE`. For pointer-to-member constants it either computes a byte offset for fields, including anonymous aggregate traversal, or reconstructs pointer-to-member-function constants with `expand_ptrmemfunc_cst`/`build_ptrmemfunc1`. For `CONSTRUCTOR` nodes it recursively expands contained element values.
- `mark_use` is the main recursive walker. It rejects unsupported GCC builtins when requested, marks reads, and then pattern-matches expression forms to optimize or rewrite them:
  - substitutes constant outer variables or optimized lambda captures in rvalue contexts,
  - processes outer automatic variable references through capture/lookup helpers,
  - descends through member access, comma, conditional, conversion, and location-wrapper nodes,
  - preserves lvalue/reference semantics when recursive rewrites return altered nodes,
  - emits the volatile-assignment deprecation warning when an assignment value is used.
- The wrapper entry points merely select `rvalue_p`, `read_p`, and builtin-rejection policy for common contexts.
- `mark_discarded_use` implements the special standard rule that discarded-value expressions still perform lvalue-to-rvalue conversion for volatile glvalues only in certain syntactic forms; it recursively normalizes those forms before delegating to `mark_use`.
- `mark_exp_read` recursively marks the underlying declarations/operands as read so warnings like `-Wunused-but-set-variable` have accurate data.
- `fold_for_warn` short-circuits in unevaluated contexts, uses a constexpr-evaluation sentinel to avoid `DECL_UID` instability, prefers `fold_non_dependent_expr` while templates are being processed, and otherwise falls back to `maybe_constant_value` plus `c_fully_fold`.
- `wrap_with_if_consteval` builds a synthetic statement-expression: begin statement expr, build an `if` flagged as `consteval`, emit the expression as the `then` clause, and finish the wrapper.

## Dependencies
- Front-end AST and semantic utilities from `cp-tree.h`.
- Constant and folding helpers such as `byte_position`, `expand_ptrmemfunc_cst`, `build_ptrmemfunc1`, `fold_non_dependent_expr`, `maybe_constant_value`, `c_fully_fold`.
- Lambda/capture and outer-scope helpers such as `current_lambda_expr`, `process_outer_var_ref`, and capture-proxy predicates.

## Integration Points
- Supports semantic analysis and warning passes that need to distinguish lvalue/rvalue use, discarded-value use, and true reads.
- Feeds constant lowering for later middle-end consumption when C++-specific constants must be represented in more general tree form.
- Cooperates with constexpr and template machinery by carefully avoiding unsafe evaluation in `fold_for_warn`.
- The `if consteval` wrapper is an IR-building utility for front-end features that need to conditionally execute only during constant evaluation.

## Risks
- `mark_use` mutates tree operands in place while also preserving source locations and value categories; mistakes there can silently distort semantics or diagnostics.
- Lambda capture optimization paths depend on precise type/category checks; an overly aggressive substitution could break capture correctness.
- `cplus_expand_constant` cannot lower pointer-to-member constants until class completion, so callers must tolerate partially expanded constants.
- Warning-oriented folding is intentionally conservative in templates and unevaluated contexts; changing that balance risks spurious instantiations or debug-comparison instability.

## Test/Build Signals
- The volatile-assignment warning path references `OPT_Wvolatile`, indicating direct diagnostics coverage.
- Comments cite language rules around discarded-value expressions and constant evaluation, suggesting tests exercise subtle standard-conformance edge cases.
- The file is compact and utility-like, so regressions would likely surface broadly in semantic-analysis, warning, and constexpr-related tests rather than in a dedicated build step.

# Research: sources/gcc/gcc/gimplify-me.cc

## Purpose

`gimplify-me.cc` provides a small middle-end utility layer for turning arbitrary `tree` expressions back into valid GIMPLE operands or for repairing statements whose operands are no longer in legal GIMPLE form after transformations such as inlining. It is explicitly not the full front-end lowering pipeline; it is a targeted regimplification toolkit used by later passes.

## Important APIs/data structures

- `force_gimple_operand_1(tree expr, gimple_seq *stmts, gimple_predicate gimple_test_f, tree var)` is the core helper. It rewrites `expr` until it satisfies both `is_gimple_val` and the caller-provided predicate, accumulating any pre-statements into `stmts`.
- `force_gimple_operand(tree expr, gimple_seq *stmts, bool simple, tree var)` is a convenience wrapper selecting `is_gimple_val` for simple operands or `is_gimple_reg_rhs` for more general RHS forms.
- `force_gimple_operand_gsi_1(...)` and `force_gimple_operand_gsi(...)` run the same conversion and splice the generated sequence directly before or after a `gimple_stmt_iterator`.
- `gimple_regimplify_operands(gimple *stmt, gimple_stmt_iterator *gsi_p)` walks an existing statement and regimplifies each operand in place, inserting any new prerequisite statements before the statement and, in some cases, a copy-out assignment after it.
- Key supporting data structures come from other headers: `tree`, `gimple`, `gimple_seq`, and `gimple_stmt_iterator`.
- The file relies on imported predicates and builders such as `is_gimple_val`, `is_gimple_reg_rhs`, `is_gimple_lvalue`, `rhs_predicate_for`, `gimple_build_assign`, `make_ssa_name`, and `create_tmp_reg`.

## Control flow

- `force_gimple_operand_1` first short-circuits if `expr` already satisfies `is_gimple_val` and the caller predicate.
- Otherwise it pushes a gimplify context with SSA-awareness based on `gimple_in_ssa_p(cfun)`, suppresses source location noise by temporarily setting `input_location` to `UNKNOWN_LOCATION`, and optionally rewrites the request into a `MODIFY_EXPR` if the caller supplied a preferred destination variable.
- Void-valued non-`MODIFY_EXPR` expressions are emitted only for side effects through `gimplify_and_add`, returning `NULL_TREE`.
- All other cases run through `gimplify_expr(..., gimple_test_f, fb_rvalue)` and assert that the result is not `GS_ERROR`.
- The `_gsi_` variants call the core helper, then insert the generated sequence using `gsi_insert_seq_before` or `gsi_insert_seq_after` depending on the `before` flag and requested iterator update mode.
- `gimple_regimplify_operands` uses statement-kind dispatch:
  - `GIMPLE_COND`, `GIMPLE_SWITCH`, and `GIMPLE_OMP_ATOMIC_LOAD` regimplify their specific controlling operands with `is_gimple_val`.
  - `GIMPLE_ASM` treats outputs and inputs specially by parsing constraints. Outputs are forced to legal lvalues, with in-out outputs allowing minimal lvalues. Inputs choose between lvalue and asm-value predicates depending on whether memory-only addressing is required.
  - The default path iterates operands from last to first so RHS side effects remain ordered before LHS effects for calls, assignments, and asm-like cases.
- After operand rewriting, it checks whether the statement LHS now requires a temporary to preserve valid GIMPLE form. That happens for several cases, including register-typed LHS on potentially trapping or impure calls, non-register LHS with register-typed storage, or non-aggregate non-BLKmode destinations.
- When a temporary is needed, the function replaces the statement LHS with a new temporary or SSA name and queues a post-assignment `lhs = temp` after the statement.
- Finally it inserts any pre-sequence before the statement, any post statement after it, pops the gimplify context, and calls `update_stmt(stmt)` so later passes rescan operands and metadata.

## Dependencies

- Includes: `config.h`, `system.h`, `coretypes.h`, `backend.h`, `tree.h`, `gimple.h`, `ssa.h`, `stmt.h`, `stor-layout.h`, `tree-eh.h`, `gimple-iterator.h`, `gimplify.h`, and `gimplify-me.h`.
- The implementation depends on global GCC compilation state such as `cfun` and `input_location`.
- It relies on the generic gimplifier (`push_gimplify_context`, `pop_gimplify_context`, `gimplify_expr`, `gimplify_and_add`) plus CFG/iterator insertion APIs.
- Constraint parsing for `GIMPLE_ASM` comes from `parse_output_constraint` and `parse_input_constraint`.

## Integration points

- This file is included by many middle-end transformations that synthesize or mutate expressions after initial lowering, including loop optimizers, vectorization, if-conversion, OpenMP expansion, UBSan instrumentation, address analysis, inlining, and CFG manipulation.
- `force_gimple_operand*` functions serve as the safe bridge from tree-building code to GIMPLE-legal operands.
- `gimple_regimplify_operands` is used when a pass has already modified an existing statement and needs to restore operand legality without reconstructing the statement from scratch.
- SSA integration is explicit: when in SSA form and a destination variable is a GIMPLE register, new temporaries become SSA names.

## Risks

- The helpers assume callers choose the correct predicate for the context. Using an overly weak predicate may admit a form later consumers reject; using an overly strong one may introduce unnecessary temporaries and statements.
- `input_location` is intentionally scrubbed during regimplification. That avoids misleading locations for synthesized code, but it can reduce source fidelity if used in the wrong phase.
- `gimple_regimplify_operands` depends on subtle statement-class rules and reverse operand traversal to preserve side-effect order. Incorrect edits here could introduce miscompilations rather than obvious crashes.
- The LHS temporary-creation logic mixes type legality, trapping behavior, call purity flags, and aggregate return conventions. Regressions in this decision tree would likely surface only in niche optimization pipelines.
- `GIMPLE_ASM` handling is constraint-sensitive and therefore target- and syntax-dependent; mistakes here could break valid inline asm operand lowering.

## Test/build signals

- The implementation uses `gcc_assert(ret != GS_ERROR)` to fail hard if regimplification cannot produce a valid form.
- It calls `update_stmt(stmt)` after in-place rewrites, signaling that operand scanning and derived metadata are expected to be recomputed by GCC infrastructure.
- Include-graph evidence shows this code is exercised indirectly by many middle-end passes, so build coverage is broad even without dedicated local test scaffolding in the file itself.

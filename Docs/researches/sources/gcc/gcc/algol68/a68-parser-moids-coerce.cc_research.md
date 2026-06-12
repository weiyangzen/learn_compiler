# Research: sources/gcc/gcc/algol68/a68-parser-moids-coerce.cc

## Purpose

`a68-parser-moids-coerce.cc` is the follow-up pass to mode checking. Instead of discovering types, it revisits the already typed parse tree and inserts explicit coercion nodes wherever the mode checker concluded a context requires them. The result is a semantically normalized tree where implicit Algol 68 coercions are represented structurally for later phases.

## Important APIs and Data Structures

The entry point is `a68_coercion_inserter(NODE_T *)`. It mirrors the packet split used by the checker and delegates to either `coerce_enclosed` for ordinary programs or module-specific walkers for prelude packets.

The central macro is:

- `A68_INSERT_COERCIONS(n, p, q)`: expands to `a68_make_strong((n), (p), MOID(q))`, which is the primitive responsible for wrapping a node in coercion structure.

The pass again uses `SOID_T` to express the required context mode, but unlike the checker it assumes `MOID(p)` and `TAX(p)` are already trustworthy.

Key helpers include:

- `coerce_unit`, `coerce_enclosed`, and `coerce_formula`: recursive dispatchers mirroring the tree shape handled by the checker,
- `coerce_serial`, `coerce_conditional`, `coerce_int_case`, and `coerce_united_case`: apply the expected context to terminal units in multi-branch constructs,
- `coerce_call`, `coerce_slice`, `coerce_selection`, `coerce_cast`, and `coerce_argument_list`: insert structure-specific coercions around calls, row operations, selections, and argument lists,
- `get_monad_moid` and `coerce_monad_oper`: read previously resolved operator tags to determine operand coercions.

## Control Flow

`a68_coercion_inserter` starts at the packet root. Particular programs are coerced in a strong-void context, matching the expectation that top-level statements elaborate for effect. Prelude packets recurse into `coerce_module_declaration`.

The main traversal is `coerce_unit`. It strips wrapper grammar nodes, then dispatches by semantic form:

- identifiers, denotations, generators, formulas, calls, slices, selections, casts, relations, assignments, and routines all receive `A68_INSERT_COERCIONS` against the caller's expected `SOID_T`,
- enclosed constructs recurse into clause-specific coercion walkers,
- `NIHIL`, `SKIP`, and `JUMP` receive limited special handling because they are not ordinary value-producing expressions.

Formula coercion relies on operator tags computed earlier. `coerce_formula` inspects `MOID(op)` and the operator's parameter pack, then coerces the left and right operands to those operand modes. `coerce_monad_formula` does the same for monadic operators.

Serial and branch constructs mirror the mode checker. `coerce_serial` only applies the enclosing expected mode to terminal positions; intermediate units are coerced to `STRONG VOID`. Conditionals, integer cases, and conformity clauses first coerce their enquiry expressions to `BOOL`, `INT`, or the inferred union mode, then coerce each resulting branch to the caller's expected mode.

Where a construct changes the resulting visible mode, the pass updates `MOID(p)` with `a68_depref_rows` so the final tree state reflects the inserted coercions.

## Dependencies

The file depends almost entirely on semantic state produced earlier:

- `MOID(p)` must already identify each node's mode,
- `TAX(p)` on operators must already point to the chosen declaration,
- `ATTRIBUTE(p)` on ambiguous specifications must already have been rewritten to `CALL`, `SLICE`, or related concrete forms.

Through `a68.h` it uses:

- coercion constructors such as `a68_make_strong`,
- mode helpers such as `a68_depref_rows`,
- parse-tree navigation and mutation macros,
- standard mode globals like `M_VOID`, `M_BOOL`, `M_INT`, and `MEEK`/`STRONG`.

It also depends on `options.h` only indirectly through shared parser state from the previous phase.

## Integration Points

This pass is tightly integrated with `a68-parser-moids-check.cc`. The checker computes the semantic intent; this file materializes it. If the checker misannotates a node, this file will insert the wrong coercions without re-validating the decision.

It also feeds later frontend phases:

- the scope checker must see the final coercion nodes because it treats coercions such as `ROWING`, `UNITING`, `PROCEDURING`, and `VOIDING` specially,
- lowering/code generation benefits from explicit coercion structure instead of reconstructing implicit coercion semantics from context.

The module-text path means prelude packets receive the same normalization as user programs, which keeps downstream code uniform.

## Risks

- The pass assumes prior phases were correct. It does little defensive checking of `MOID`/`TAX` consistency, so earlier bugs can become tree-shape corruption here.
- `A68_INSERT_COERCIONS` is broad and powerful. Inserting coercions at the wrong tree level can change both semantics and scope behavior, especially for names vs. values.
- Formula coercion depends on the exact operator parameter pack ordering. Any mismatch between operator declaration shape and operand traversal would mis-coerce expressions silently.
- `JUMP`, `NIHIL`, and other control-oriented constructs have bespoke handling. They are easy places for regressions because they do not follow the ordinary value path.
- Several helpers mutate `MOID(p)` after coercion using `a68_depref_rows`. That makes later consumers sensitive to both the original and normalized modes.

## Test/Build Signals

Relevant validation signals are:

- parse trees should contain explicit coercion nodes after this pass for assignments, calls, selectors, formulas, branch results, and format items,
- scope checking should still pass, especially for `ROWING`, `UNITING`, dereferencing, and proceduring coercions that affect lifetime analysis,
- branch-heavy constructs such as conditionals, integer cases, conformity cases, and serial clauses should preserve the result modes computed by the checker,
- failures here are likely to appear as later scope/lowering errors rather than immediate build failures, so end-to-end parser tests are the strongest signal.

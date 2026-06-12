# Research: sources/gcc/gcc/d/toir.cc

## Purpose
`toir.cc` lowers D frontend statement AST nodes into GCC tree IR. It manages binding levels, statement lists, labels/gotos, structured control flow, exception constructs, GNU extended asm, and function-body emission. It is the main statement-side bridge from DMD AST semantics to backend-consumable GCC trees.

## Important APIs/data structures
- Scope helpers: `push_binding_level`, `pop_binding_level`, `push_stmt_list`, `pop_stmt_list`, and `add_stmt`.
- Label helpers: `pop_binding_label`, `pop_label`, plus `d_label_entry` / `d_label_use_entry` state reachable through `d_function_chain->labels`.
- `class IRVisitor : public Visitor`: the core lowering visitor for D `Statement` subclasses.
- Within `IRVisitor`, important helpers include `build_stmt`, `start_scope`, `end_scope`, `finish_scope`, `lookup_label`, `define_label`, `do_label`, `do_jump`, `check_goto`, `lookup_bc_label`, `push_break_label`, and `push_continue_label`.
- Entry point `build_function_body(FuncDeclaration *fd)`.

## Control flow
The file first defines generic tree-building utilities. `push_binding_level` allocates a GCC binding contour used mainly for debug info and goto legality. `push_stmt_list`/`pop_stmt_list` build nested `STATEMENT_LIST`s, with `pop_stmt_list` collapsing single-statement lists for cleaner trees. `add_stmt` filters empty/no-side-effect expressions, warns about ignored results, splits comma expressions, repairs missing locations, and appends into the current statement list.

`build_function_body` creates an `IRVisitor`, sets `input_location` from the function declaration, and visits `fd->fbody`.

`IRVisitor` drives nearly all statement lowering:
- Scope-bearing statements call `start_scope` and `finish_scope`/`end_scope` to produce `BIND_EXPR`s only when variables exist.
- Loops create explicit break/continue labels and lower bodies inside `LOOP_EXPR`s with gotos to exit labels.
- `if`, `switch`, and variable-case switches lower to `COND_EXPR`, `SWITCH_EXPR`, or manual if/goto chains depending on frontend flags.
- Label/goto handling stores unresolved forward jumps in the function label table and later validates that gotos do not enter `try` or `catch` scopes.
- Returns handle D-specific cases such as hidden-reference returns, NRVO-style return rewriting, constructor/struct-literal return-value optimization, and `main`/`extern(C) main` void-to-int adjustments.
- Throws lower to runtime helper calls after validating C++/COM restrictions.
- `TryCatchStatement` and `TryFinallyStatement` map to `TRY_CATCH_EXPR`, `CATCH_EXPR`, and `TRY_FINALLY_EXPR`, with D versus C++ catch behavior split through `LIBCALL_BEGIN_CATCH` and `LIBCALL_CXA_*` helpers.
- GNU extended asm builds output/input/clobber/label lists, validates constraints, and emits `ASM_EXPR` with volatility and inline markers.

Several frontend constructs are asserted unreachable because earlier frontend passes are expected to lower them first: `while`, `foreach`, `foreach range`, `synchronized`, and plain `AsmStatement`.

## Dependencies
- D AST classes from `dmd/statement.h`, `dmd/expression.h`, `dmd/declaration.h`, and related headers.
- GCC tree and statement APIs from `tree.h`, `stmt.h`, `tree-iterator.h`, `function.h`, and `toplev.h`.
- D backend glue in `d-tree.h` for expression lowering, conversions, runtime calls, symbol lookup, and declaration setup.
- Runtime helpers from `runtime.cc` indirectly through `build_libcall`.

## Integration points
- Works directly with `d_function_chain`, `current_function_decl`, and GCC binding/block machinery.
- Consumes expression-lowering helpers from other D backend files, so statement lowering and expression lowering are tightly interleaved.
- Exception handling integrates with GCC EH builtins and D/C++ runtime catch helpers.
- Switch lowering relies on frontend analysis flags like `hasVars` and associated case/default statement objects.

## Risks
- This file mixes language semantics, debug/block bookkeeping, and low-level tree-shape requirements; subtle edits can break codegen far from the changed site.
- Goto legality across `try`/`catch` scopes is tracked manually using mutable label metadata and binding-level traversal.
- Return lowering has many D-specific fast paths for hidden references and temporaries; these are high risk for wrong-code around aggregates.
- Several constructs are assumed already lowered by earlier passes; if frontend behavior changes, `gcc_unreachable()` sites can turn valid programs into ICEs.
- Constraint parsing in `GccAsmStatement` depends on GCC asm rules and can easily diverge from D frontend expectations.

## Test/build signals
- Almost every nontrivial D function body exercises this file.
- High-value regression coverage includes nested loops with labeled break/continue, goto into/out of exception scopes, switch with variable cases, try/catch/finally, hidden-reference aggregate returns, and GNU asm with labels.
- Failures manifest as malformed CFG/tree IR, wrong debug scopes, EH misbehavior, or optimizer crashes downstream rather than immediate syntax errors.

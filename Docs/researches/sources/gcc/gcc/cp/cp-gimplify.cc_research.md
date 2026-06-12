# Research: sources/gcc/gcc/cp/cp-gimplify.cc

## Purpose

`cp-gimplify.cc` is the C++ frontend's lowering and pre-gimplification layer. It converts C++-specific frontend trees into forms the shared GENERIC/GIMPLE pipeline can consume, performs C++-aware constant folding, expands or erases frontend-only nodes, and inserts language-specific instrumentation and diagnostics before the middle end takes over.

## Important APIs/Data Structures

- `cp_genericize(tree fndecl)`: main entry point for lowering a C++ function body from frontend trees to GENERIC, including invisible-reference parameter fixups and final `c_genericize`.
- `cp_gimplify_expr(tree *expr_p, gimple_seq *pre_p, gimple_seq *post_p)`: C++ langhook implementation for expression-level gimplification.
- `cp_fold_function(tree fndecl)` and `cp_fold_function_non_odr_use(tree fndecl)`: pre-gimplification walkers that fold expressions, with a reduced mode for non-ODR-use folding before constexpr body capture.
- `process_and_check_pending_immediate_escalating_fns()`: resolves deferred immediate-escalation / `consteval` promotion checks after template instantiation settles.
- `cp_fold(tree x, fold_flags_t flags)`: central recursive C++-aware constant folder with caches keyed by folding mode.
- `cp_fold_immediate(tree *tp, mce_value, tree decl)`: walk used to evaluate immediate-function calls, diagnose invalid uses, and promote escalating functions to `consteval`.
- `cp_genericize_data`: per-walk lowering context carrying visited-set state, nested bind scopes, OpenMP tracking state, enclosing try-block state, sanitizer suppression, and invisible-reference handling mode.
- `cp_genericize_omp_taskreg`: OpenMP-specific context used to infer sharing/firstprivate behavior for class objects during genericization.
- `cp_fold_data`: walker state for folding, combining visited-set protection with folding flags.
- `source_location_table_entry` plus `source_location_table`: cache for deduplicated `std::source_location::__impl` constants.
- `deferred_escalating_exprs`: GC-managed set collecting functions and address-taking expressions that may need later immediate-function validation.

## Control Flow

The file has two intertwined pipelines.

First, the folding pipeline:

- `cp_fold_function` optionally runs `cp_fold_immediate_r` first for C++20-and-later immediate-function semantics.
- It then walks the body with `cp_fold_r`, which calls `cp_fold` in pre-order and selectively descends into subtrees that still need explicit handling.
- `cp_fold` performs C++-specific simplifications that generic folders do not know about, such as:
  - folding C++-only tree codes;
  - turning simple library wrappers like `std::move`/`forward` into casts;
  - evaluating frontend builtins like `__builtin_source_location`;
  - constexpr evaluation of eligible calls;
  - preserving special behavior for non-ODR-use folding and manifestly-constant-evaluated contexts.

Second, the lowering pipeline:

- `cp_genericize` rewrites invisible-reference parameters/results, skips already-cloned GIMPLE functions, and walks `DECL_SAVED_TREE` with `cp_genericize_tree`.
- `cp_genericize_tree` drives `cp_genericize_r`, which eliminates or rewrites frontend-only nodes such as `IF_STMT`, `TRY_BLOCK`, `HANDLER`, `USING_STMT`, `PTRMEM_CST`, `SPACESHIP_EXPR`, contracts statements, and OpenMP-specific trees.
- After the tree walk, `cp_maybe_instrument_return` appends unreachable/UBSan return instrumentation for non-void functions that can fall off the end.
- Finally, generic shared lowering continues via `c_genericize`.

`cp_gimplify_expr` sits later in the pipeline and handles residual C++ constructs during gimplification. It special-cases aggregate initialization, empty classes, OpenMP loops, immediate-function builtins, ordered argument evaluation, pointer-to-member constants, lifetime-DSE clobbers, and other constructs that require C++ semantics while generating GIMPLE-friendly forms.

## Dependencies

- Depends heavily on `cp-tree.h` tree codes, C++ declarations, and semantic predicates.
- Bridges into the generic lowering layer through `gimplify.h`, `gimple.h`, and shared helpers like `c_genericize` and `c_gimplify_expr`.
- Uses sanitizer support from `c-family/c-ubsan.h` and `asan.h` for reference/member-call instrumentation and return checks.
- Integrates with OpenMP support through `omp-general.h` and C++ OpenMP helpers.
- Depends on target hooks and backend policies (`targetm`, `predict.h`, `output.h`) for return warnings, dispatch decisions, and prediction metadata.
- Uses contracts support via `contracts.h` to lower assertion/precondition/postcondition trees.

## Integration Points

- Exported hooks/functions from this file are used by the C++ langhook table through `cp-objcp-common.h`.
- `cp_gimplify_expr` is the language hook named by `LANG_HOOKS_GIMPLIFY_EXPR`.
- `cp_genericize` and `cp_fold_function` are frontend pipeline steps that prepare function bodies before middle-end optimization.
- `fold_builtin_source_location`, `build_source_location_impl`, and `get_source_location_impl_type` connect frontend builtins to constant object materialization.
- Immediate-function handling integrates with the parser/semantic phase by consuming trees already marked as immediate or immediate-escalating and by mutating function declarations when promotion to `consteval` is required.
- OpenMP logic here establishes sharing/copy-constructor obligations early enough that later lowering does not miss semantic requirements for class objects.

## Risks

- The file is highly stateful: behavior depends on flags such as `ff_genericize`, `ff_mce_false`, `ff_only_non_odr`, sanitizer options, optimization level, and language dialect. Incorrect flag combinations can silently change semantics.
- Folding runs in a pre-order walk even though many transformations are naturally bottom-up; correctness relies on explicit recursion inside `cp_fold` plus caches to avoid exponential behavior.
- Immediate-function escalation is deferred across phases. Bugs in `deferred_escalating_exprs` bookkeeping could either miss required diagnostics or report them too late.
- Lowering of frontend-only trees is destructive. Once nodes like `PTRMEM_CST`, contracts statements, or `USING_STMT` are erased/replaced, later diagnostics and passes depend on the rewritten form being complete.
- OpenMP handling forces template instantiation of copy constructors/destructors during lowering; missing one of those paths can surface as late backend failures rather than clean semantic diagnostics.
- Several code paths deliberately suppress warnings or sanitize selectively for static initializers, invisible references, and special builtins; regressions here are easy to miss because they affect diagnostics rather than codegen only.

## Test/Build Signals

- The file contains explicit guards for dialect-sensitive behavior (`cxx17`, `cxx20`, reflection, contracts, immediate escalation), so it is a hotspot for feature-regression coverage.
- It embeds multiple diagnostic paths (`-Wreturn-type`, `-Wattributes`, `-Wterminate`, `-Wc++11-compat`, allocation-size warnings), indicating tests should cover both code generation and emitted diagnostics.
- Sanitizer integration points (`SANITIZE_NULL`, `SANITIZE_ALIGNMENT`, `SANITIZE_VPTR`, `SANITIZE_RETURN`) imply dedicated runtime-instrumentation tests are relevant.
- The presence of `clear_fold_cache()` and multiple fold caches suggests repeated frontend compilation/tests are sensitive to stale cached trees if lifecycle handling regresses.
- `std::source_location` support materializes static constants and finalizes decls, so compile-only tests around builtin folding and debug/location stability are natural signals.

# Research: sources/gcc/gcc/c-family/c-gimplify.cc

## Purpose
`c-gimplify.cc` lowers C-family front-end trees into GENERIC/GIMPLE-friendly form before later middle-end optimization and SSA work. It handles two main jobs in this file: converting structured control-flow trees (loops, switches, OpenMP loop constructs, named `break`/`continue`) into lower-level control flow, and performing a small set of C-specific expression gimplification rewrites such as shift-count normalization, self-modifying integer promotion handling, FMA contraction, and special-case built-in lowering.

## Important APIs/data structures
- `ubsan_walk_array_refs_r` is a pre-genericization walker that instruments array and access-with-size references when `SANITIZE_BOUNDS` is enabled, with care to avoid double instrumentation on shared trees.
- `enum bc_t`, `bc_label[2]`, and `bc_hash_map` maintain break/continue targets for nested and optionally named loops/switches.
- `begin_bc_block`, `finish_bc_block`, `note_named_bc`, `release_named_bc`, `save_bc_state`, `restore_bc_state`, and `get_bc_label` form the break/continue label management API used during lowering.
- `expr_loc_or_loc` centralizes "use node location if known, otherwise fallback" behavior for better statement and debug marker placement.
- `genericize_c_loop` is the core loop-lowering routine shared by `for`, `while`, and `do` statements. It synthesizes labels, gotos, condition branches, debug markers, and placement rules for condition-variable cleanup in C++ loop forms.
- `genericize_for_stmt`, `genericize_while_stmt`, `genericize_do_stmt`, `genericize_switch_stmt`, `genericize_continue_stmt`, `genericize_break_stmt`, `genericize_omp_for_stmt`, and `genericize_omp_metadirective_stmt` handle specific structured statement node kinds.
- `c_genericize_control_stmt` is the dispatcher used while walking statement trees, and `c_genericize_control_r` wraps it as a `walk_tree` callback for the C front end.
- `c_genericize` is the main per-function entry point for control-structure lowering, UBSan array instrumentation, duplicated-branch warnings, and original-tree dumping.
- `c_build_bind_expr` constructs a `BIND_EXPR` and associated `BLOCK` structure when a scope needs explicit representation.
- `c_gimplify_expr` implements the file's expression-side rewrites before generic `gimplify_expr` processing completes.

## Control flow
- `c_genericize` starts at a function declaration. If bounds sanitization is enabled, it first walks `DECL_SAVED_TREE` with `ubsan_walk_array_refs_r` to instrument array references before shared subtrees are lowered away.
- For non-C++ front ends, it then pushes the current function, saves break/continue state, walks the saved tree with `c_genericize_control_r`, deletes any temporary named-loop map, restores prior state, and pops the function context.
- `c_genericize_control_stmt` switches on structured statement node kinds. Loop nodes are lowered through `genericize_c_loop`; `BREAK_STMT` and `CONTINUE_STMT` become direct gotos to synthesized labels; `SWITCH_STMT` becomes `SWITCH_EXPR`; OpenMP loop-like nodes get continue-label plumbing added around their bodies.
- `genericize_c_loop` is the main transformation engine. It pre-walks condition/setup/increment trees, allocates break/continue labels, records named loop labels, walks the body, and then emits one of several goto-based loop skeletons depending on whether the condition is absent, constant zero, constant nonzero, or needs canonicalization to the loop tail.
- C++ condition-variable loops are handled specially by appending the lowered condition/body/increment sequence into the `BIND_EXPR` or nested `TRY_FINALLY_EXPR` cleanup chain stored in `cond_prep`/`cond_cleanup`.
- After body lowering, `genericize_c_loop` appends continue labels, optional debug begin markers, increment expressions, entry jumps, condition checks, and finally the break label if used.
- `c_gimplify_expr` handles targeted expression rewrites: converts odd shift counts to an unsigned type, routes promoted integer pre/post inc/dec through `gimplify_self_mod_expr`, recognizes `x*y+z` and signed variants for early FMA/FMS/FNMA/FNMS contraction when `-ffp-contract=on`, and rewrites two-argument `BUILT_IN_CLZG`/`BUILT_IN_CTZG` calls with nonconstant fallback operands into explicit conditional expressions.

## Dependencies
- Uses GCC middle-end and tree infrastructure including `tree`, `walk_tree`, `gimplify.h`, `gimple.h`, `function.h`, `cgraph.h`, `tree-pass.h`, `internal-fn.h`, and `omp-general.h`.
- Sanitizer integration depends on `c-ubsan.h` helpers such as `ubsan_maybe_instrument_array_ref`.
- Debug and warning behavior depend on `dumpfile.h`, duplicated-branch analysis, and `MAY_HAVE_DEBUG_MARKER_STMTS`.
- FMA contraction queries `direct_internal_fn_supported_p` and current function property state (`cfun->curr_properties`) to ensure contraction only happens in the intended early gimplification phase.

## Integration points
- Called from the C-family front ends as part of lowering a parsed function body into a form the generic gimplifier and middle end can consume.
- Cooperates with C++ by skipping the control-structure genericization pass there; the C++ front end lowers these constructs separately but still shares helper logic such as `genericize_c_loop` entry points where appropriate.
- Produces IR used by later SSA, CFG, optimization, sanitizer, and dump passes.
- The `c_build_bind_expr` helper integrates scope information with the block tree used for debug info and lexical nesting.
- Dump output under `TDI_original` makes this pass visible in developer diagnostics and debugging workflows.

## Risks
- Break/continue lowering is stateful. Incorrect save/restore or named-label bookkeeping can corrupt nested-loop semantics or mis-handle named `break`/`continue`.
- The UBSan walker deliberately avoids double instrumentation on shared trees; changing traversal order or duplicate suppression can reintroduce missing diagnostics or duplicate instrumentation.
- Loop lowering manipulates locations and emits explicit gotos. Small mistakes can degrade debug info, branch prediction hints, or case/fallthrough diagnostics without obviously breaking compilation.
- FMA contraction is intentionally limited to initial gimplification. If its gating conditions drift, GCC could contract across statement boundaries and violate language semantics.
- The `c_gimplify_expr` special cases are narrow and performance-sensitive; incorrect rewriting of shift counts or `clzg`/`ctzg` builtins could alter undefined-behavior handling or code generation quality.

## Test/build signals
- This file does not define local selftests.
- Practical signals come from successful GCC builds, gimplification-dependent testsuite coverage, sanitizer tests, OpenMP lowering tests, duplicated-branch warnings, and dumps of `TDI_original` trees.
- Because the file transforms front-end trees very early, regressions often surface broadly: malformed GENERIC, broken CFG shape, wrong diagnostics, or optimizer/testsuite failures in unrelated later passes.

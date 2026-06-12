# Research: sources/gcc/gcc/tree-inline.cc

## Purpose
This file is GCC's tree/GIMPLE body duplication engine for inlining, cloning, versioning, partial cloning, and related expression-copying tasks. It performs declaration/type remapping, parameter/result materialization, CFG/basic-block copying, callgraph edge maintenance, EH/debug metadata rewriting, and post-copy folding/cleanup. It also contains the instruction-cost model used by inlining heuristics.

## Important APIs/Data Structures
- Global heuristic state:
  - `eni_size_weights`
  - `eni_time_weights`
  initialized by `init_inline_once`.
- Core remapping and duplication helpers:
  - `insert_decl_map`
  - `remap_ssa_name`
  - `remap_gimple_op_r`
  - `copy_tree_body_r`
  - `remap_gimple_stmt`
  - `copy_bb`
  - `copy_body`
  These functions turn source-tree/GIMPLE nodes into destination nodes while preserving or rebuilding SSA names, blocks, types, and special metadata.
- Declaration/result materialization helpers:
  - `copy_decl_to_var`, `copy_result_decl_to_var`, `copy_decl_no_change`, `copy_decl_maybe_to_var`
  - `declare_return_variable`
  - `setup_one_parameter`
  - `initialize_inlined_parameters`
  They define how `PARM_DECL` and `RESULT_DECL` become caller-visible temporaries or clone-local declarations.
- Inlining and versioning entry points:
  - `optimize_inline_calls`
  - `maybe_inline_call_in_expr`
  - `tree_function_versioning`
  - `copy_gimple_seq_and_replace_locals`
  - `copy_fn`
- Safety/legality checks:
  - `copy_forbidden`
  - `inline_forbidden_p_stmt`
  - `inline_forbidden_p`
  - `tree_inlinable_function_p`
  - `tree_versionable_function_p`
- Heuristic/cost model:
  - `estimate_move_cost`
  - `estimate_operator_cost`
  - `estimate_num_insns`
  - `estimate_num_insns_seq`
  - `estimate_num_insns_fn`

## Control Flow
There are four dominant control-flow pipelines in this file.

First, legality checking gates duplication. `copy_forbidden` caches function-level reasons a body cannot be copied, such as non-local labels or saved local-label addresses. `inline_forbidden_p_stmt` then scans GIMPLE for inlining blockers like `alloca`, `setjmp`/`longjmp`, varargs builtins, non-local goto, `__builtin_return`, `__builtin_apply_args`, or computed goto. `tree_inlinable_function_p` combines attribute checks, function-wide legality checks, warnings, and sticky `DECL_UNINLINABLE` caching.

Second, full call-site inlining is driven by `optimize_inline_calls`. It prepares a `copy_body_data` context, walks basic blocks, and asks `gimple_expand_calls_inline`/`expand_call_inline` to replace eligible `GIMPLE_CALL` statements. `expand_call_inline` locates the callee through cgraph edges, builds a lexical block for debug info, allocates a fresh declaration map, initializes callee parameters from actual arguments, creates or reuses a return slot via `declare_return_variable`, imports local variables, copies the callee CFG with `copy_body`, then rewrites or removes the original call. After block traversal, `optimize_inline_calls` folds newly created statements, purges dead EH/abnormal edges, renumbers blocks, updates callgraph state, and requests SSA/CFG cleanup work.

Third, clone/version creation is handled by `tree_function_versioning`. It constructs a new `FUNCTION_DECL`/`cfun`, copies debug args and static chain state, applies optional IPA parameter adjustments and replacement maps, remaps lexical blocks and local declarations, duplicates the CFG with `copy_body`, injects synthesized initialization statements, updates clone metadata, then runs fold/CFG/SSA repairs. This path differs from direct inlining because it creates a new function body and can copy only selected basic blocks for partial cloning.

Fourth, low-level remapping is shared across all duplication modes. `copy_tree_body_r` and `remap_gimple_op_r` recursively replace local declarations, SSA names, labels, types, constants, blocks, and some OpenMP clause substructures. `remap_gimple_stmt` rebuilds statements that need structure-aware handling, especially returns, bind/try/catch/OpenMP forms, debug stmts, and EH-sensitive calls. `copy_bb` inserts the remapped statements into a fresh basic block, performs regimplification when substitutions make operands non-GIMPLE, rewrites varargs pack builtins, drops or adjusts selected internal calls, tracks statements for later folding, and duplicates or redirects callgraph edges according to the mode in `copy_body_data`.

## Dependencies
This file sits at the center of GCC middle-end infrastructure and includes a wide span of subsystems:
- core IR and lowering: `tree.h`, `gimple.h`, `gimple-iterator.h`, `gimple-fold.h`, `gimplify.h`, `tree-cfg.h`, `tree-ssa.h`, `tree-dfa.h`
- CFG/SSA maintenance: `cfghooks.h`, `cfganal.h`, `tree-into-ssa.h`, `tree-ssa-live.h`, `tree-cfgcleanup.h`
- callgraph and IPA: `cgraph.h`, `symbol-summary.h`, `symtab-clones.h`, `symtab-thunks.h`
- EH/debug/profile support: `tree-eh.h`, `except.h`, `debug.h`, `value-prof.h`
- loop/OpenMP/sanitizer/target hooks: `cfgloop.h`, `builtins.h`, `target.h`, `asan.h`
- constant folding and layout/type support: `fold-const.h`, `stor-layout.h`, `attribs.h`, `langhooks.h`
The breadth of includes reflects that inlining is not a local tree transform; it mutates nearly every form of middle-end metadata.

## Integration Points
- The file is the implementation behind the public contract in `tree-inline.h`.
- It integrates with cgraph at several layers: selecting callee edges, duplicating/moving edges while copying statements, deleting inlined callees from the caller edge list, and rebuilding references after cloning.
- It integrates with SSA form by remapping default defs and names, temporarily invalidating virtual operands, then relying on later `update_ssa`/cleanup passes to restore consistency.
- It integrates with IPA parameter rewriting through `ipa_param_body_adjustments`, which can remove statements, change parameter lists, and inject extra initialization code during versioning.
- It integrates with debug info generation by cloning lexical blocks, generating debug binds/source binds, resetting bindings at end-of-life, and preserving abstract origins for copied declarations.
- It integrates with OpenMP/SIMT and sanitizer internals through clause-specific copying, special handling of `IFN_GOMP_SIMT_ENTER`, and selective dropping of TSAN/ASAN internal calls.

## Risks
- This subsystem concentrates many invariants: CFG shape, SSA form, EH region numbering, debug provenance, block trees, and callgraph edges. A bug in one remapping path can surface later as verifier failures or miscompilation far from the original copy site.
- The inliner accepts multiple operation modes through flags in `copy_body_data`, so accidental reuse of a context with the wrong `transform_*` combination can silently produce semantically wrong clones.
- Debug handling is intentionally deferred and conditional; failures in `processing_debug_stmt`, dead-SSA tracking, or `debug_map` population can degrade debug info in hard-to-diagnose ways.
- The code contains many target-, language-, and feature-specific branches for builtins, OpenMP, thunks, invisible reference returns, and sanitizer intrinsics. Those branches reduce generality and increase regression risk when new IR forms are added.
- Post-copy correctness relies on follow-up repairs such as folding, dead-edge purging, unreachable-block deletion, dominance recalculation, loop fixup, and `update_ssa`; skipping one of these stages would leave malformed IL.

## Test/Build Signals
- The file contains many `gcc_assert`/`gcc_checking_assert` checks and explicit verifier-oriented comments, which is a strong signal that checking builds are expected to exercise these paths.
- `optimize_inline_calls` and `tree_function_versioning` return or trigger standard GCC cleanup tasks like `TODO_update_ssa` and `TODO_cleanup_cfg`, showing this file is wired into the normal pass manager repair pipeline.
- The implementation emits dump output for inlining decisions and preserves profile counts, debug markers, and condition-coverage IDs, which are signals that regression suites inspect both optimization behavior and metadata quality.
- Because this file handles generic inlining, cloning, constexpr-style copying, OpenMP constructs, and sanitizer internals, broad GCC tests that cover IPA inlining, SSA verification, EH, debug info, OpenMP, and sanitizer lowering all indirectly validate it.

# Research: sources/gcc/gcc/ipa-inline-transform.cc

## Purpose
`ipa-inline-transform.cc` applies previously made inlining decisions to the callgraph and function bodies. It handles clone creation or reuse, edge redirection, speculative-edge cleanup, function-body preservation for other clones, profile rescaling, optimization-flag propagation, and final GIMPLE-level inline integration for a function.

## Important APIs/data structures
- Global counters
  `ncalls_inlined` and `nfunctions_inlined` count applied inline transformations.
- Removal predicates
  `can_remove_node_now_p_1` and `can_remove_node_now_p` decide whether the last offline copy of a callee or alias/comdat group can be removed immediately.
- Clone-management helpers
  `master_clone_with_noninline_clones_p`, `clone_inlined_nodes`, `save_inline_function_body`, `preserve_function_body_p`, `maybe_materialize_called_clones`.
- Speculation cleanup
  `check_speculations_1`, `check_speculations`, and `push_all_edges_in_set_to_vec`.
- Polymorphic-constructor/destructor marking
  `mark_all_inlined_calls_cdtor`.
- Core transformation APIs
  `inline_call` mutates the callgraph for one inline edge.
  `inline_transform` applies all pending inline plan changes to a function body.
- Clone-source summary
  `function_summary<tree *> *ipa_saved_clone_sources` records previous body holders when preserving inline-clone bodies.

## Control flow
There are two main execution paths.

For an individual decided edge, `inline_call` performs callgraph-level mutation:
1. Validate the edge is inlineable and normalize `to` to the outermost inlined-to caller.
2. Rescale caller profile if AFDO/nonzero mismatches require it, and disable `update_original` when profile inconsistencies would make callee count updates unsafe.
3. If the caller is a thunk, expand it first so a real body exists for integration.
4. Mark the edge inlined (`inline_failed = CIF_OK`) and propagate callee personality/optimization constraints into the caller, including dropping strict aliasing or copying FP-related flags when needed.
5. Redirect through alias chains to the ultimate callee and opportunistically remove dead aliases.
6. Propagate TU-retention flags.
7. Call `clone_inlined_nodes` to either reuse the last offline copy or create/redirect clones recursively through already-inlined descendants.
8. Merge modref and function summaries, propagate indirect-call information, remove useless speculations, and update overall size summaries.
9. Maintain `calls_comdat_local`, update whole-unit size counters, and increment `ncalls_inlined`.

`clone_inlined_nodes` is the heart of callgraph clone handling. When `duplicate` is true, it either:
- reuses the callee node directly if it is the last removable offline copy and doing so is safe for recursion/comdat/clone constraints, or
- creates a clone and redirects the edge to it.
It then marks the chosen callee as `inlined_to`, clears pending IPA transforms, and recurses into nested inlined callees.

For per-function body application, `inline_transform` runs after the callgraph plan is ready:
1. Bail out if the current `cfun` was already post-inlined.
2. Materialize clones whose declarations differ from the current node.
3. Clear statement references and, if sibling inline clones still need the original body, preserve it with `save_inline_function_body`.
4. Rescale BB profile counts to the node's profile.
5. Materialize called clones when parameter-adjusted debug info or nested inline bodies require it.
6. Redirect call statements to match final callgraph callees, including callback edges.
7. Remove old references and invoke `optimize_inline_calls` when profitable or necessary.
8. Run CFG fixups, mark `cfun->after_inlining`, and request SSA virtual updates if needed.

`save_inline_function_body` rewrites clone-tree ownership so one clone becomes the concrete holder of the old body while other inline clones are repointed to its copied declaration. This is necessary because later inline expansion may still need the pre-transform body even after the current node starts changing.

## Dependencies
- GCC callgraph/clone infrastructure: `cgraph_node`, `cgraph_edge`, alias traversal, `create_clone`, `remove`, `materialize_clone`, thunk support
- IPA summaries: `ipa_size_summaries`, `ipa_fn_summaries`, modref summaries, indirect call propagation
- Tree/GIMPLE inline machinery: `tree_function_versioning`, `optimize_inline_calls`, CFG and BB profile updates, `execute_fixup_cfg`
- Optimization metadata handling: function-specific optimization nodes and reload through `set_cfun`
- Profile machinery: `profile_count` scaling and consistency checks

## Integration points
- `inline_call` is the bridge between inline decisions stored in the callgraph and actual graph mutation.
- `inline_transform` bridges those graph mutations into concrete body rewriting in the current function.
- Summary updates after inlining (`ipa_merge_modref_summary_after_inlining`, `ipa_merge_fn_summary_after_inlining`, `ipa_update_overall_fn_summary`) keep later IPA passes synchronized with transformed code.
- Clone preservation via `ipa_saved_clone_sources` integrates with later materialization and reuse of function bodies across clone trees.
- Speculation cleanup and indirect-call propagation show tight coupling with devirtualization/speculative-call infrastructure.

## Risks
- This file is mutation-heavy and profile-sensitive. Inconsistencies in call counts or clone ownership can propagate into later heuristics and optimization passes.
- Immediate callee removal is guarded by many alias/comdat/virtual/devirtualization conditions. Relaxing them incorrectly could delete bodies still needed elsewhere.
- The optimization-flag propagation logic intentionally weakens caller assumptions when the callee is less permissive. Missing one flag family could make the integrated body semantically unsafe.
- `save_inline_function_body` rewires clone trees and declarations directly; mistakes here would be hard to diagnose because later materialization depends on this hidden ownership rewrite.
- Callback edges and speculative edges require special handling beyond ordinary direct callees, so regressions can hide in less common callgraph shapes.

## Test/build signals
- The file emits detailed dump diagnostics around profile rescaling, dropped flags, body preservation, and callgraph transformations.
- It uses assertions to enforce invariants such as non-inlined-to callees, successful thunk expansion path assumptions, and clone-tree consistency.
- Behavior differs significantly across LTO, thunk, AFDO/profile, COMDAT, speculative-call, and callback-edge cases, so those modes are important validation axes.
- `inline_transform` ends by setting TODO flags for SSA/CFG repair, which is a concrete build signal that correctness depends on downstream cleanup passes running as expected.

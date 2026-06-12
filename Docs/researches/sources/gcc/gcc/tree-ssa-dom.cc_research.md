# Research: sources/gcc/gcc/tree-ssa-dom.cc

## Purpose
This file implements GCC's tree SSA dominator optimizations pass. It performs constant and copy propagation, redundant expression elimination, simple redundant store elimination, condition simplification, edge-derived equivalence propagation, and jump threading while walking the dominator tree.

## Important APIs and data structures
- `pass_dominator` / `make_pass_dominator`: pass registration and execution entry point for the `"dom"` pass.
- `dom_opt_dom_walker`: dominator-tree walker that applies optimizations block by block through `before_dom_children`, `optimize_stmt`, and `after_dom_children`.
- `edge_info`: cached per-edge equivalence container stored in `edge->aux`, with `simple_equivalences` and `cond_equivalences`.
- `dom_jt_state` and `dom_jt_simplifier`: glue between DOM facts and the jump-threading engine.
- `const_and_copies` and `avail_exprs_stack`: external analysis structures used to record current copy/constant facts and available expressions along the dominator walk.
- Key helpers:
  - `record_temporary_equivalences`
  - `record_equivalences_from_phis`
  - `record_equivalences_from_incoming_edge`
  - `record_equivalences_from_stmt`
  - `eliminate_redundant_computations`
  - `cprop_into_stmt`
  - `simple_iv_increment_p`

## Control flow
`pass_dominator::execute` builds the main optimization state: available-expression tables, copy/constant tables, EH-fixup tracking, dominance and loop information, DFS back-edge marks, edge-equivalence caches, a `gimple_ranger`, a path query, and a jump-threader. It then runs `dom_opt_dom_walker` over the dominator tree.

When the walker enters a block, it records temporary edge facts from the unique incoming dominator edge, records PHI-derived equivalences, optionally seeds global ranges from edges known to fall through from unreachable branches, copy-propagates into successor PHIs, and then iterates statements. For each statement, `optimize_stmt` first reduces uniform-vector comparisons to scalar comparisons, propagates constants/copies/ranges into operands, folds modified statements, tries to simplify control flow, looks up redundant expressions in the available-expression stack, performs simple redundant store elimination, and records any new equivalences created by surviving assignments. If a condition or switch becomes constant, it returns the taken edge so the walker and threader can exploit the result.

`record_temporary_equivalences` imports edge-derived facts, including conditional truths and simple assignments implied by comparisons, and may back-propagate further equivalences through dominating uses. `record_equivalences_from_stmt` handles direct assignments and store inversions for later redundant-load discovery. `simple_iv_increment_p` recognizes induction-variable increment patterns and is used by redundancy logic to avoid rewriting canonical IV updates in unsafe ways.

After the walk, the pass exports global ranges, updates any modified statements, updates SSA before jump threading, frees edge-info caches, then threads jumps and cleans up EH and noreturn fallout. It records statistics, finalizes loop state, and releases all temporary tables before returning.

## Dependencies
- GCC dominator walking, jump threading, SSA propagation, CFG cleanup, and range-query infrastructure.
- Value simplification and folding: `fold-const.h`, `gimple-fold.h`.
- Loop and EH support: `cfgloop.h`, `tree-eh.h`, `tree-into-ssa.h`.
- Range systems: `tree-vrp.h`, `vr-values.h`, `gimple-range.h`, `gimple-range-path.h`.
- Alias and memory reasoning for redundant store/load handling.

## Integration points
- Registered as the `"dom"` GIMPLE pass and returns `TODO_cleanup_cfg | TODO_update_ssa` as finish requirements in pass metadata.
- Tightly integrated with the jump-threader: DOM both discovers edge facts for threading and later applies the generated jump threads.
- Uses `gimple_ranger` and path queries to combine classic DOM equivalence reasoning with modern range information.
- Cooperates with EH cleanup, noreturn call fixups, loop metadata, SSA updating, and expression hash tables that other GCC passes also rely on.

## Risks
- This file mixes many transformations in one walk, so ordering matters; small changes in when facts are recorded or when statements are folded can affect later redundancy and threading decisions.
- Edge equivalences are cached in `edge->aux` for one iteration only; stale ownership or cleanup mistakes would corrupt later passes.
- Redundant-store elimination and copy propagation both depend on precise memory and alias reasoning; over-aggressive substitutions could introduce miscompilations.
- CFG-altering optimizations happen before jump threading and EH cleanup are fully finalized, so the pass is sensitive to deferred maintenance discipline.
- `simple_iv_increment_p` exists partly to avoid destabilizing induction-variable analysis; missing that guard would risk loop-optimization regressions.

## Test/build signals
- The pass advertises required properties `PROP_cfg | PROP_ssa` and finish TODOs for CFG cleanup and SSA update, which is the build-time contract for pipeline integration.
- Statistics counters record eliminated redundant expressions, constants propagated, and copies propagated.
- Extensive `TDF_DETAILS` dumps trace statement optimization, replacement decisions, EH cleanup scheduling, noreturn fixups, and hash-table statistics, providing strong observability for regressions.
- Successful execution also depends on later consumers tolerating updated SSA and any jump-threaded CFG; failures there often reflect bugs in this pass's maintenance steps.

# Research: sources/gcc/gcc/tree-ssa-loop-unswitch.cc

## Purpose
This file implements tree-SSA loop unswitching. It handles two related cases:
- classic unswitching of innermost loops by cloning the loop around an invariant `if` or `switch` predicate
- outer-loop guard hoisting, where an invariant guard around an inner loop is moved outside without duplicating the loop body

The implementation is designed to simplify loop bodies while constraining code growth with explicit budgeting.

## Important APIs/data structures
The central data structure is `unswitch_predicate`, which packages:
- the boolean condition used for unswitching
- the `lhs` being constrained
- true/false value ranges
- merged ranges used when predicates accumulate along a recursive predicate path
- successor-edge identity and profile count
- a unique predicate number for bitmap tracking

Other important state:
- `bb_predicates`: cache from basic block to candidate predicates
- `predicate_vector`: the path of already-applied predicates when recursively unswitching
- `ranger`: the active `gimple_ranger` used for range-based simplification

Core routines include:
- `tree_ssa_unswitch_loops`
- `init_loop_unswitch_info`
- `find_unswitching_predicates_for_bb`
- `evaluate_control_stmt_using_entry_checks`
- `simplify_loop_version`
- `evaluate_bbs`
- `evaluate_loop_insns_for_predicate`
- `tree_unswitch_single_loop`
- `tree_unswitch_loop`
- `tree_unswitch_outer_loop`
- `find_loop_guard`
- `hoist_guard`
- `clean_up_after_unswitching`

## Control flow
`tree_ssa_unswitch_loops` is the driver. It marks maybe-undefined SSA names, enables Ranger, hoists eligible outer-loop guards from inner-loop nests, and then scans innermost loops for full unswitch opportunities.

For innermost loops:
1. Reject cold loops and loops expected not to iterate.
2. Build predicate caches and estimate loop size.
3. `init_loop_unswitch_info` gathers candidate predicates and may widen the working loop to an enclosing no-sibling outer loop if all candidates remain invariant there and code growth is still within limits.
4. `tree_unswitch_single_loop` evaluates each candidate by estimating reachable basic blocks on the true and false paths under the current predicate path.
5. If a candidate fits the remaining budget, it versions the loop with `tree_unswitch_loop`, updates SSA, simplifies both loop versions by folding conditions or pruning switch edges, and then recurses on both specialized loops.

For outer-loop guard hoisting:
1. `find_loop_guard` searches for an invariant guard that skips the real inner-loop body while leaving the rest of the outer loop effectively empty and side-effect free on the skipped path.
2. `hoist_guard` copies the guard into the preheader, rewrites the original guard to a constant, updates probabilities, and repairs exit PHIs.

After any unswitching, `clean_up_after_unswitching` removes dead switch cases associated with ignored edges and clears pass-private edge flags.

## Dependencies
This file depends on:
- loop cloning/manipulation via `loop_version` and related helpers
- SSA maintenance and maybe-undef tracking
- dominance and CFG analysis
- Ranger and range folding (`gimple-range.h`)
- profile counts/probabilities for profitability and CFG repair
- switch/condition inspection in GIMPLE form

It also uses loop-body size estimation and just-once-per-iteration checks from broader loop infrastructure to keep transformations within budget and structurally safe.

## Integration points
The pass is exposed as `make_pass_tree_unswitch` and gated by `flag_unswitch_loops`. It integrates with later CFG cleanup, SSA update, dominance invalidation, and all passes that benefit from simpler loop bodies after specialization. The outer-loop guard-hoist path is especially integration-heavy because it preserves the inner loop and rewires preheaders, exit PHIs, and profile metadata rather than simply cloning a loop.

## Risks
The file manages substantial structural complexity. Profitability is heuristic and budget-based, so bad estimates can still cause undesirable code growth. Correctness is guarded by refusing predicates whose operands are defined inside the loop or may be undefined, but that also means missed opportunities. There is an explicit FIXME in `tree_unswitch_single_loop` about handled-predicate bookkeeping after recursion, indicating known subtlety in repeated-opportunity discovery. The outer-loop guard-hoist path is additionally conservative: it requires a single inner loop, a single suitable exit, side-effect-free skipped regions, and PHI arguments that can safely be reused on the new bypass edge.

## Test/build signals
The pass requires CFG and runs only when `flag_unswitch_loops != 0` and the function has more than one loop. It returns `TODO_cleanup_cfg` whenever unswitching or guard hoisting changed the CFG. Internally it uses `dbg_cnt (loop_unswitch)`, dump messages for optimized and missed cases, explicit `update_ssa (TODO_update_ssa_no_phi)`, and conditional freeing of dominator info after dead switch-edge removal. Those are strong indicators that validation happens through CFG/SSA integrity and transformation-specific regression tests.

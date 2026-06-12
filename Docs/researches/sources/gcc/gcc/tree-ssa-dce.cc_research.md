# Research: sources/gcc/gcc/tree-ssa-dce.cc

## Purpose
This file implements tree SSA dead code elimination in both conservative and aggressive control-dependence-aware modes. It identifies necessary statements, propagates necessity backward through SSA and memory dependencies, and removes everything else while repairing CFG, SSA, EH, debug, and some profiling state.

## Important APIs and data structures
- `perform_tree_ssa_dce (bool aggressive)`: main driver for both DCE variants.
- `pass_dce` and `pass_cd_dce`: pass wrappers for normal `"dce"` and aggressive `"cddce"` modes.
- `simple_dce_from_worklist (bitmap, bitmap)`: exported cheap DCE helper for callers that already know a set of potentially dead defs.
- Global work structures:
  - `worklist` of necessary statements.
  - `processed` bitmap of SSA names already traced.
  - `last_stmt_necessary`, `bb_contains_live_stmts`, `visited_control_parents` for aggressive control-dependence handling.
  - `control_dependences *cd` for block-to-edge dependence queries.
  - alias-walk accounting fields `visited`, `longest_chain`, `total_chain`, `nr_walks`, `chain_ovfl`.
- Marking helpers: `mark_stmt_necessary`, `mark_operand_necessary`, `mark_stmt_if_obviously_necessary`, `mark_control_dependent_edges_necessary`.
- Elimination helpers: `remove_dead_phis`, `remove_dead_stmt`, `eliminate_unnecessary_stmts`, `propagate_counts`.

## Control flow
`perform_tree_ssa_dce` sets up dominance info, loop/SCEV support if aggressive mode needs finiteness reasoning, and then calls `tree_dce_init`. In aggressive mode it also computes post-dominators, allocates control-dependence structures, and marks DFS back edges. The first analysis phase, `find_obviously_necessary_stmts`, walks all PHIs and statements, clearing stale flags and immediately preserving statements with visible side effects, hard control-flow semantics, required debug behavior, or non-removable memory effects.

The second phase, `propagate_necessity`, repeatedly pops necessary statements and marks their SSA defs, PHI inputs, memory-reaching defs, and in aggressive mode their controlling branches. Memory propagation splits into precise and fallback paths: non-aliased explicit loads can stop at dominating kills, while aliased loads and calls walk may-def chains. If alias-walk cost grows beyond heuristics, the pass drops to a simpler mode that conservatively marks all reachable defs necessary.

The final phase, `eliminate_unnecessary_stmts`, traverses dominated blocks in reverse statement order so debug substitutions keep enough def information. It removes dead PHIs, dead statements, redundant free/delete users whose allocations are already dead, and dead control statements by selecting a surviving outgoing edge and rewriting CFG metadata. It also updates debug binds, counts for empty but still-live blocks, EH cleanup requirements, and loop-fixup state. `tree_dce_done` tears down temporary structures, and the driver returns `TODO_update_ssa | TODO_cleanup_cfg` when anything changed.

`simple_dce_from_worklist` is intentionally much narrower: it consumes a bitmap of dead-def candidates, checks zero-use conditions, strips dead call LHSes when side effects remain, skips non-removable EH-sensitive or multi-def asm cases, recursively adds input defs to the bitmap, and then deletes PHIs or statements directly.

## Dependencies
- Core GCC IR and pass infrastructure: GIMPLE, SSA, CFG, dominance, EH, loops, and SCEV headers.
- Memory-side-effect analysis: virtual operands, alias walks, `ipa-modref` queries.
- Control dependence analysis via post-dominators and `control_dependences`.
- Builtin and call semantics for allocation, free/delete, atomics, `__cxa_atexit`, and OpenACC internal functions.
- Debug and profile support: debug binds, block counts, statistics counters, dump hooks.

## Integration points
- Two pass registrations share the same engine: `"dce"` for conservative mode and `"cddce"` for aggressive control-dependence-aware mode.
- Callers elsewhere in GCC can use `simple_dce_from_worklist` as a cheap local cleanup without running the whole pass.
- The pass coordinates with CFG cleanup, SSA updating, loop fixups, dead EH edge cleanup, and SCEV cache management through returned TODO flags and explicit helper calls.
- Allocation/free pairing logic and modref queries let DCE cooperate with call-side optimizations instead of treating every heap-related call as inherently live.

## Risks
- Correctness depends on matching visible side effects precisely; under-marking necessity can silently remove required control flow, EH behavior, or memory operations.
- Alias-walk precision is budgeted. Once `chain_ovfl` trips, the pass intentionally gets more conservative, so compile-time protection is built in but optimization quality becomes input-sensitive.
- Control-dependent branch removal rewrites CFG edges aggressively, including stripping EH/ABNORMAL flags from the kept edge when the branch is proven useless; that is profitable but delicate.
- Reverse-order deletion protects debug info, which means future edits that change traversal order could regress debug bind quality without breaking functional tests.
- Specialized removal cases for allocation/free, `__cxa_atexit`, atomics, and new/delete pairs are semantic hot spots; each depends on exact builtin and flag interpretation.

## Test/build signals
- Build registration is explicit through `pass_data_dce` and `pass_data_cd_dce`, both requiring `PROP_cfg | PROP_ssa`.
- Statistics counters track deleted statements and PHIs, and `print_stats` emits detailed ratios under dump flags.
- The file contains many guarded dump messages for marking, worklist propagation, statement deletion, and CFG decisions, which are the main forensic signals when DCE behavior changes.
- Returned TODO flags, dominance invalidation, and EH cleanup requests are concrete runtime signals that this pass changed the function materially.

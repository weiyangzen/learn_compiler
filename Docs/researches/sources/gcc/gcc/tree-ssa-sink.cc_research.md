# Research: sources/gcc/gcc/tree-ssa-sink.cc

## Purpose
This file implements GCC's tree-level code sinking pass. It moves computations and some stores downward in the CFG when doing so is legal and profitable, reducing redundant executions or concentrating work closer to actual uses. It also performs a limited "common store sinking" transformation that merges equivalent predecessor stores through a virtual PHI before the general per-block sinking walk.

## Important APIs/Data Structures
- Local analysis helpers:
  - `find_bb_for_arg`
  - `all_immediate_uses_same_place`
  - `nearest_common_dominator_of_uses`
  - `do_not_sink`
  - `select_best_block`
  - `statement_sink_location`
- Store-specific transformation:
  - `sink_common_stores_to_bb`
- Per-block and per-pass drivers:
  - `sink_code_in_bb`
  - `pass_sink_code::execute`
  - `make_pass_sink_code`
- State and signals:
  - `sink_stats` with `sunk` and `commoned` counters
  - `virtual_operand_live`, used to validate load/store motion against live virtual memory state
  - `pass_data_sink_code`, which defines required SSA/CFG properties and `TODO_update_ssa`

## Control Flow
1. `pass_sink_code::execute` initializes loop data, splits insertion edges, connects infinite loops to exit, marks DFS back edges, and computes dominator plus post-dominator information.
2. It constructs `virtual_operand_live`, computes an inverted reverse postorder over the function's CFG, and visits each basic block with `sink_code_in_bb`.
3. `sink_code_in_bb` first tries `sink_common_stores_to_bb`, which looks for predecessor stores feeding a merge block's virtual PHI. If all predecessor defs are compatible, it optionally inserts a value PHI, removes the original stores, and re-inserts one merged store at the top of the join block.
4. The block walker then scans statements backward. For each statement, `statement_sink_location` checks legality and profitability:
  - only assignments and `const`/`pure` calls that return once
  - exactly one SSA def
  - no side effects, BB-ending behavior, explicit-reg-variable-sensitive BLKmode cases, abnormal PHI involvement, or zero-use dead definitions
  - additional restrictions for VDEF-producing stores and VUSE-reading loads
5. If uses are spread across multiple locations, the pass computes a nearest common dominator of uses, adjusts it for live virtual memory state when handling loads, and chooses a final block with `select_best_block`.
6. `select_best_block` walks up the dominator tree from the latest legal location toward the original block, preferring shallower loop nests and blocks that improve control dependence while rejecting hazard locations through `do_not_sink`.
7. When a move is approved, the pass rewrites affected virtual uses for skipped paths if the statement produces a VDEF, physically moves the statement, and increments `sink_stats.sunk`.
8. After the walk, the pass reports statistics, frees temporary dominance state, removes fake exit edges, finalizes loop data, and returns CFG/SSA cleanup flags.

## Dependencies
- CFG and dominance infrastructure:
  - `cfghooks.h`
  - `cfganal.h`
  - `tree-cfg.h`
  - `cfgloop.h`
- GIMPLE and SSA manipulation:
  - `gimple.h`
  - `gimple-iterator.h`
  - `ssa.h`
  - `tree-dfa.h`
  - `tree-ssa-live.h`
- Tree semantics and legality checks:
  - `fold-const.h`
  - `stor-layout.h`
  - `tree-eh.h`
- Pass framework:
  - `tree-pass.h`
  - `backend.h`

## Integration Points
- Registered as the `"sink"` GIMPLE pass via `make_pass_sink_code`, so it participates directly in GCC's optimization pipeline.
- Relies on prior SSA form and CFG validity, and returns `TODO_update_ssa` so the pass manager repairs SSA after code motion.
- Uses `split_edges_for_insertion` and optional CFG cleanup, tying it to surrounding edge-splitting and cleanup passes.
- Cooperates with virtual operand tracking rather than independently recomputing memory SSA, which keeps it aligned with GCC's broader SSA/live-memory infrastructure.
- The file-level TODO comments explicitly position the pass relative to more advanced future work such as scalar-promotion-based store sinking and PDE/SSU-PRE style sinking.

## Risks
- The legality surface is broad: EH behavior, abnormal edges, loop vectorization profitability, irreducible regions, virtual operand updates, and post-dominance constraints all have to stay synchronized.
- Store sinking is deliberately conservative. The implementation refuses many aliasing and multi-use cases because incorrect VDEF motion would require PHI insertion or more advanced memory reasoning.
- `sink_common_stores_to_bb` can extend lifetimes by introducing PHIs or moving stores to merge points, which may hurt register allocation even when it helps dynamic execution counts.
- The pass removes some dead non-VDEF statements opportunistically during backward scanning; that interacts with exception behavior and depends on `can_delete_dead_exceptions`.
- Profitability is heuristic. The pass prefers shallow loop nests and certain post-dominating placements, but those choices may still trade off differently against later optimizations on some targets.

## Test/Build Signals
- The pass emits optimization-dump messages for sinking decisions and common-store merges, making tree-dump regression tests a likely primary validation mechanism.
- Statistics counters (`"Sunk statements"`, `"Commoned stores"`) provide coarse runtime observability during bootstrap or pass-tuning work.
- The code references a specific regression example (`gcc.dg/tree-ssa/ssa-sink-13.c`) in comments, which is a direct signal that GCC tests already exercise at least part of this behavior.
- Because the pass rewrites SSA, CFG placement, and virtual operands, failures are likely to show up in both optimizer-correctness tests and bootstrap verification rather than in isolated unit-style checks.

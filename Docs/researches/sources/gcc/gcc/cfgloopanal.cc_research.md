# Research: sources/gcc/gcc/cfgloopanal.cc

## Purpose
`cfgloopanal.cc` implements analysis utilities over GCC loop metadata rather than maintaining the loop tree itself. It answers profitability and structure questions such as whether a block executes once per iteration, whether irreducible regions remain after recognized loops are stripped, how many instructions a loop contains, what its expected iteration count is from profile data, which exit is the likely one, and how costly added register pressure may be.

## Important APIs/Data Structures
- Structural predicates: `just_once_each_iteration_p`, `mark_irreducible_loops`, `get_loop_level`, `mark_loop_exit_edges`, `single_likely_exit`, `get_loop_hot_path`.
- Size/cost summaries: `num_loop_insns`, `average_num_loop_insns`, `estimate_reg_pressure_cost`, `init_set_costs`.
- Profile/trip-count helpers: `loop_count_in`, `expected_loop_iterations_by_profile`, `maybe_flat_loop_profile`, `expected_loop_iterations_unbounded`, `expected_loop_iterations`.
- Target-tuned cost state: `default_target_cfgloop` and `this_target_cfgloop` hold register availability and cost heuristics.

## Control Flow
- `just_once_each_iteration_p` is a fast structural test: the candidate BB must dominate the latch, belong directly to the loop, and not be marked irreducible.
- `mark_irreducible_loops` is the heaviest analysis path:
  - Clear previous irreducible flags from all BBs and edges.
  - Build a reduced graph that ignores exit-to-EXIT edges and recognized latch edges.
  - Collapse certain loop transitions to loop representatives to isolate cycles that are not already modeled as natural loops.
  - Run SCC analysis (`graphds_scc`) and mark edges/blocks that remain within the same SCC as irreducible.
  - Set the `LOOPS_HAVE_MARKED_IRREDUCIBLE_REGIONS` state flag.
- Loop-size helpers enumerate the loop body from [`sources/gcc/gcc/cfgloop.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloop.cc) and count nondebug RTL insns, either raw or weighted by block profile counts.
- Profile-based trip-count estimation uses `loop_count_in` and header counts:
  - `expected_loop_iterations_by_profile` computes `(header_count - entries) / entries`, with reliability gated on profile quality and consistency.
  - `maybe_flat_loop_profile` decides whether the profile is likely synthetic or capped by comparing CFG-derived estimates against cached loop bounds/estimates.
  - `expected_loop_iterations_unbounded` falls back to `param_avg_loop_niter` when profile is unusable, then clamps to known max-iteration bounds.
- Register-pressure estimation is initialized in `init_set_costs` by synthesizing representative move/spill sequences and querying target costs, then used by `estimate_reg_pressure_cost` to model optimization tradeoffs.
- Exit-oriented helpers mark `EDGE_LOOP_EXIT`, choose a likely unique exit when there is no single syntactic exit, and build a hot in-loop path by following the highest-probability non-exit successor until revisiting or returning to the header.

## Dependencies
- Depends on [`sources/gcc/gcc/cfgloop.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloop.h) for loop structure and helper APIs.
- Uses graph algorithms from `graphds.h`, branch prediction/profile types from `predict.h` and `sreal.h`, and RTL/target cost machinery from `emit-rtl.h`, `expr.h`, `regs.h`, and `function-abi.h`.
- Relies on global CFG/loop state such as dominators, `cfun`, and loop state flags.

## Integration Points
- Provides analysis inputs to loop optimization passes that decide on unrolling, versioning, vectorization, and invariant motion.
- Feeds back into transformation code in [`sources/gcc/gcc/cfgloopmanip.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloopmanip.cc), especially around profile scaling (`maybe_flat_loop_profile`, `single_likely_exit`, `loop_count_in`).
- Cross-checks loop modeling from [`sources/gcc/gcc/cfgloop.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloop.cc) by recomputing irreducible regions and deriving loop-entry counts from CFG profile.

## Risks
- The irreducible-loop finder intentionally builds a transformed graph; mistakes in representative mapping can overmark or undermark irreducible regions and mislead later transforms.
- Profile-derived iteration counts are heuristic and can be inconsistent with other cached loop estimates. The file explicitly treats guessed/static profiles with suspicion.
- Instruction-count helpers are RTL-centric and approximate profitability rather than proving semantic facts.
- Register-pressure cost modeling is target-heuristic-heavy; incorrect target register/clobber accounting changes optimization decisions, not just diagnostics.

## Test/Build Signals
- `mark_irreducible_loops` and the `LOOPS_HAVE_MARKED_IRREDUCIBLE_REGIONS` flag are major runtime correctness signals later checked by loop verification.
- Dump-file detail output in profile estimation paths exposes inconsistent or suspicious loop profile information.
- Changes here tend to show up as profitability/regression shifts in loop optimization tests rather than immediate structural failures, except for irreducible-loop marking which is structurally verified.

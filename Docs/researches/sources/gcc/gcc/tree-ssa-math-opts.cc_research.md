# Research: sources/gcc/gcc/tree-ssa-math-opts.cc

## Purpose
This file implements several SSA-based GIMPLE math optimization passes in GCC. Its responsibilities span reciprocal common-subexpression elimination, `sin`/`cos`/`cexpi` sharing, `pow`/`powi` expansion into cheaper SSA expressions, widening/highpart multiply formation, fused multiply-add formation, saturation-pattern recognition, and a set of related arithmetic simplifications that run over tree SSA form.

## Important APIs/Data Structures
- `struct occurrence`: transient dominator-subtree node used by reciprocal CSE. It tracks the basic block, inserted reciprocal definitions, child/sibling relationships, division counts, and whether the block originally contained a division.
- Pass entrypoints and factories:
  - `make_pass_cse_reciprocals`
  - `make_pass_cse_sincos`
  - `make_pass_expand_pow`
  - `make_pass_optimize_widening_mul`
- Reciprocal helpers:
  - `insert_bb`
  - `register_division_in`
  - `compute_merit`
  - `insert_reciprocals`
  - `replace_reciprocal`
  - `replace_reciprocal_squares`
  - `optimize_recip_sqrt`
  - `execute_cse_reciprocals_1`
- Pow expansion helpers:
  - `powi_cost`
  - `powi_as_mults_1`
  - `powi_as_mults`
  - `gimple_expand_builtin_powi`
  - `gimple_expand_builtin_pow`
  - `expand_pow_as_sqrts`
- Arithmetic conversion helpers surfaced by the main dom walk:
  - `convert_mult_to_widen`
  - `convert_mult_to_fma`
  - `convert_to_divmod`
  - `convert_mult_to_highpart`
- `math_opts_dom_walker`: reverse-dominance walker that applies many local transforms after children are processed, while coordinating FMA deferral state and optional CFG cleanup reporting.
- Per-pass statistics structs:
  - `reciprocal_stats`
  - `sincos_stats`
  - `widen_mul_stats`

## Control Flow
1. Reciprocal CSE starts in `pass_cse_reciprocals::execute`, which builds dominance and post-dominance information, scans floating-point SSA defs from arguments, PHIs, and statements, and calls `execute_cse_reciprocals_1` per candidate def.
2. `execute_cse_reciprocals_1` walks immediate uses of one SSA name, records division-containing blocks in an `occurrence` subset tree, computes profitability, inserts reciprocal computations in profitable dominators, and rewrites eligible divisions into multiplies. It also handles square-denominator cases and a specialized `1/sqrt(a)` reshaping path via `optimize_recip_sqrt`.
3. `pass_cse_sincos::execute` scans call statements, filters combined builtins for `sin`, `cos`, and `cexpi`, checks target libc support, and invokes `execute_cse_sincos_1` on SSA-name arguments to synthesize shared computations.
4. `pass_expand_pow::execute` scans calls to `pow` and `powi`, expands cheap integer exponents into multiplication trees, sometimes synthesizes square-root chains for fractional powers, replaces the original call with new assignments, and purges dead EH edges if the call removal changed throwing behavior.
5. `pass_optimize_widening_mul::execute` renumbers GIMPLE statement UIDs, computes dominators, and runs `math_opts_dom_walker`. The walker processes PHIs first for saturation patterns, then iterates statements and dispatches by opcode or combined internal call form to widening multiply, FMA, overflow, divmod, highpart, saturation, bit-test, and compare optimizations.

## Dependencies
- Heavy dependence on GIMPLE/SSA manipulation APIs such as `gimple_build_assign`, `gsi_insert_before`, `gsi_replace`, `update_stmt`, `release_defs`, `make_temp_ssa_name`, and immediate-use iteration macros.
- Requires dominance infrastructure via `calculate_dominance_info`, `nearest_common_dominator`, `dominated_by_p`, and `dom_walker`.
- Uses target hooks and math capability checks such as `targetm.min_divisions_for_recip_mul`, `targetm.libc_has_function`, and `direct_internal_fn_supported_p`.
- Includes numerous GCC middle-end headers for folding, CFG, exception edges, builtins, internal fns, and statistics reporting.

## Integration Points
- Integrates into the tree-SSA pass pipeline through four `gimple_opt_pass` subclasses with explicit `pass_data` and `TODO_update_ssa`/`TODO_cleanup_cfg` contracts.
- Consumes and rewrites SSA form directly, so later passes depend on the updated def-use graph, inserted temporaries, and any CFG cleanup triggered here.
- Exposes `powi_as_mults` as the file’s public helper used by callers through the paired header.
- Cooperates with target configuration and optimization flags: `flag_reciprocal_math`, `flag_expensive_optimizations`, `optimize`, `flag_trapping_math`, and speed-oriented BB heuristics all gate behavior.

## Risks
- Profitability logic is heuristic and target-sensitive; wrong thresholds can increase instruction count or harm numerics/performance on some machines.
- Many transforms rewrite SSA and sometimes remove statements in-place; stale uses, missed `update_stmt` calls, or EH edge handling mistakes would silently corrupt IR.
- Reciprocal and pow rewrites interact with trapping math, exception behavior, and floating-point semantics, so incorrect gating could change observable behavior.
- `tree-ssa-math-opts.cc` mixes many unrelated transforms in one file, which raises maintenance risk and makes accidental interaction between local rewrites more likely.

## Test/Build Signals
- Each pass declares explicit `pass_data`, required SSA properties, and finish actions, which are strong build-time signals for pass-manager integration correctness.
- The file emits optimization counters through `statistics_counter_event`, giving runtime signals for reciprocal, sincos, widening-mul, divmod, highpart, and FMA activity.
- Several transforms use `dump_file` logging and `gcc_assert`/`gcc_checking_assert`, indicating they are expected to be debugged and validated in checking builds.
- Successful builds and tests need dominance, immediate-use, SSA update, and EH-cleanup paths to remain consistent after the inserted/replaced GIMPLE statements from this file.

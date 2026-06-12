# Research: sources/gcc/gcc/tree-switch-conversion.cc

## Purpose
`tree-switch-conversion.cc` implements GCC's GIMPLE-level switch lowering and switch-conversion optimizations. It has two major jobs:
- convert eligible value-producing switches into array lookups guarded by range checks
- lower general `GIMPLE_SWITCH` statements into more efficient control-flow forms such as bit tests, jump tables, or balanced decision trees

It also contains the optional "exponential index transform", which rewrites power-of-two case values to their exponents to unlock later switch conversion.

## Important APIs/Data Structures
- `switch_conversion`: main analysis/transformation class for scalar/PHI-producing switch conversion. Key methods include `collect`, `check_range`, `check_all_empty_except_final`, `check_final_bb`, `build_constructors`, `build_arrays`, `gen_inbound_check`, `exp_index_transform`, and `expand`.
- Cluster hierarchy in namespace `tree_switch_conversion`:
  - `cluster`
  - `simple_cluster`
  - `group_cluster`
  - `jump_table_cluster`
  - `bit_test_cluster`
- Decision-tree machinery:
  - `switch_decision_tree`
  - `case_tree_node`
  - `min_cluster_item`
- Small helper generators:
  - `can_log2`
  - `gen_log2`
  - `gen_pow2p`
- Pass entry points:
  - `pass_convert_switch`
  - `pass_lower_switch<O0>`
  - `make_pass_convert_switch`

## Control Flow
- `pass_convert_switch::execute` walks basic blocks, finds trailing `gswitch` statements, and invokes `switch_conversion::expand`.
- `switch_conversion::expand` runs a staged pipeline:
  1. normalize/group case labels with `group_case_labels_stmt`
  2. bail out for degenerate switches, cases better handled as bit tests/jumps, missing common successor blocks, oversized ranges, non-empty side blocks, or non-constant PHI values
  3. optionally apply `exp_index_transform` if all non-default labels are single-value powers of two and target support exists for fast log2/ffs lowering
  4. allocate temporary arrays and default-value bookkeeping
  5. build constructor vectors from final-block PHIs
  6. materialize static arrays and indexed loads
  7. insert an inbound range check, repair PHIs, prune obsolete blocks, and update dominators/CFG flags
- The general lowering path uses `switch_decision_tree::analyze_switch_statement`:
  - build `simple_cluster` objects from sorted cases
  - compute edge case density
  - greedily/optimally form `bit_test_cluster`s
  - then search remaining simple runs for profitable `jump_table_cluster`s
  - fall back to a balanced decision tree over remaining clusters
- `jump_table_cluster::emit` reconstructs a nested `gswitch` suitable for later RTL jump-table lowering, including special handling for huge `_BitInt` ranges.
- `bit_test_cluster::emit` builds `idx = (unsigned)(x - minval)`, optional entry bounds checks, a shift/mask test, and hoisted conditional branches with profile probabilities.
- `pass_lower_switch<O0>` is the later lowering stage that groups cases (except at `-O0`) and expands switches after earlier conversion opportunities have been considered.

## Dependencies
- Heavy dependence on GIMPLE/CFG/SSA infrastructure: `gimple.h`, `tree-cfg.h`, `cfghooks.h`, `tree-into-ssa.h`, `gimple-iterator.h`, `cfgloop.h`, `tree-cfgcleanup.h`.
- Uses target/cost hooks and optabs: `target.h`, `optabs-tree.h`, `insn-codes.h`, `rtl.h`, `langhooks.h`.
- Consumes profile and range information: `profile_probability`, `gimple-range.h`.
- Depends on many tree-building and folding helpers: `fold-const.h`, `gimple-fold.h`, `gimplify.h`, `gimplify-me.h`.

## Integration Points
- Integrated as GIMPLE optimization passes via `pass_convert_switch` and `pass_lower_switch`.
- Feeds later CFG cleanup and SSA repair through return `TODO` flags like `TODO_cleanup_cfg` and `TODO_update_ssa`.
- Cooperates with target lowering: jump tables are emitted only when target hooks (`have_casesi`, `have_tablejump`) and PIC constraints allow them.
- Relies on `dump_file`/`dump_flags` for diagnostics and on dominance utilities for structural repairs after CFG rewrites.
- Array-conversion output reaches decl/varpool infrastructure through static array creation and `varpool_node::finalize_decl`.

## Risks
- This file performs invasive CFG surgery. Errors in PHI repair, profile propagation, or dominator updates can leave malformed SSA/CFG that fails far downstream.
- Heuristics are cost-sensitive and target-sensitive. Wrong profitability decisions may regress performance or code size without breaking correctness.
- The exponential index transform assumes power-of-two, nonnegative, single-valued labels and target support for efficient `FFS`/log2 lowering. If any precondition is mis-modeled, the transformed switch can misbehave.
- `_BitInt` handling and large-range arithmetic require careful type normalization to avoid overflow or generating illegal range checks.
- Array conversion depends on final-block PHIs being constant-foldable and on branch bodies being structurally simple. Any missed side effect or non-empty block case would silently invalidate the synthesized array loads.

## Test/Build Signals
- Pass registration (`pass_convert_switch`, `pass_lower_switch`) and explicit `TODO_cleanup_cfg`/`TODO_update_ssa` returns show this file is expected to leave analyzable IR for later passes.
- Extensive `dump_file` output documents cluster selection, switch analysis, and conversion reasons; it is the primary debugging signal for tuning or failures.
- Frequent `gcc_assert`/`gcc_checking_assert` protect assumptions about cluster ranges, edge counts, and PHI structure.
- Real validation comes from GCC tests covering switch lowering, jump tables, bit tests, `_BitInt`, OpenMP/offloading interactions, and profile-sensitive CFG transformations.

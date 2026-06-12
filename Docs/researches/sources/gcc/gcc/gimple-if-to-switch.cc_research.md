# Research: sources/gcc/gcc/gimple-if-to-switch.cc

## Purpose
This file implements a GIMPLE pass that recognizes linear `if` / `else if` chains comparing a common integral expression and rewrites them into a single `gswitch`. The goal is to enable downstream jump-table or bit-test lowering and reduce multi-branch compare chains.

## Important APIs/data structures
- `condition_info`: per-condition record storing the `gcond`, source block, optional forwarder block, extracted case ranges, true/false edges, PHI mappings, and side-effect status.
- `if_chain`: a candidate chain of `condition_info *` with methods:
  - `check_non_overlapping_cases`
  - `is_beneficial`
- Range and cluster helpers:
  - `range_cmp`, `cluster_cmp`
  - `dump_clusters`
  - `build_case_label`, `label_cmp`
- Transformation helpers:
  - `find_conditions`
  - `convert_if_conditions_to_switch`
- Pass class `pass_if_to_switch`.

## Control flow
- `pass_if_to_switch::execute` starts by calling `mark_ssa_maybe_undefs`, then scans all blocks with `find_conditions`.
- `find_conditions` inspects each block’s last nondebug statement. If it is a `gcond`, it extracts one or more ranges:
  - directly from the condition, or
  - from a special `NE_EXPR` of a `BIT_IOR_EXPR` that encodes two ranges.
  It validates integral types, consistent expression identity, and true/false edge orientation, then records PHI mappings on both outgoing edges.
- The pass computes reverse postorder, walks blocks in dominator-friendly order, and grows chains backward along false edges while requiring:
  - a shared index expression,
  - single-predecessor blocks,
  - no side effects except possibly in the first block.
- Chains with length at least two are filtered through:
  - `check_non_overlapping_cases`, which sorts all ranges and rejects overlaps.
  - `is_beneficial`, which builds `simple_cluster` objects, merges adjacent compatible ranges, and queries jump-table and bit-test cluster builders to see whether lowering opportunities exist.
- `convert_if_conditions_to_switch` then:
  1. Creates forwarder blocks where PHI preservation requires them.
  2. Removes old chain edges/blocks.
  3. Builds sorted case labels plus default.
  4. Replaces the first condition with `gimple_build_switch`.
  5. Re-adds missing PHI arguments on new case/default edges.

## Dependencies
- Uses CFG, SSA, dominator/rev-post-order analysis, and PHI maintenance infrastructure.
- Depends heavily on `tree-switch-conversion.h` cluster utilities such as `simple_cluster`, `jump_table_cluster`, and `bit_test_cluster`.
- Also pulls in `dbgcnt.h` so the transform can be selectively throttled by the `if_to_switch` debug counter.

## Integration points
- Registered by `make_pass_if_to_switch`.
- Gate returns true only if jump-table or bit-test generation is enabled, so this pass is explicitly coupled to backend lowering capabilities.
- Produces `TODO_update_ssa`, and when changes occur it also returns `TODO_cleanup_cfg` after freeing dominance info.
- Preserves PHI semantics manually through recorded edge-to-argument mappings.

## Risks
- The transform depends on exact CFG shape; unexpected side effects, merged predecessors, or mismatched edge orientation cause candidates to be rejected.
- PHI repair is manual and split across case forwarders and default handling, so missing arguments would create malformed SSA.
- Benefit estimation is tied to cluster formation heuristics; it can miss profitable cases or keep brittle thresholds.
- Deleting intermediate blocks after rewiring makes the pass sensitive to stale dominator or edge assumptions, hence the explicit dominance invalidation.

## Test/build signals
- The pass writes optimization dumps, including cluster dumps and a location-based “transformed into a switch statement” message.
- It requires `PROP_cfg | PROP_ssa` and returns `TODO_update_ssa`, with CFG cleanup requested on successful rewrites.
- Good regression signals are dump tests that verify:
  - candidate chain discovery,
  - PHI-preserving forwarder creation,
  - emitted `gswitch`,
  - no conversion when ranges overlap or profitability checks fail.

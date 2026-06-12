# Research: sources/gcc/gcc/config/riscv/riscv-vector-costs.cc

## Purpose

This file implements the RVV-specific vectorizer cost model declared in `riscv-vector-costs.h`. Its main job is to price RVV vectorization candidates more accurately than the generic target hook can, especially when LMUL choice, segmented memory operations, VLA versus VLS selection, and vector-register pressure determine profitability.

## Important APIs/data structures

- Local helpers:
  `is_gimple_assign_or_call`, `get_first_lane_point`, `get_last_lane_point`, `get_live_range`, `get_biggest_mode`, `compute_nregs_for_mode`, `max_number_of_live_regs`, `get_store_value`, `compute_estimated_lmul`, `compute_lmul_from_conversion_ratio`, `segment_loadstore_group_size`, and `get_lmul_cost_scaling`.
- Core methods on `costs`:
  `compute_local_program_points`, `compute_local_live_ranges`, `update_local_live_ranges`, `compute_live_ranges_and_lmul`, `cleanup_live_range_data`, `compute_conversion_dynamic_lmul`, `has_unexpected_spills_p`, `analyze_loop_vinfo`, `record_potential_vls_unrolling`, `record_potential_unexpected_spills`, `better_main_loop_than_p`, `adjust_stmt_cost`, `add_stmt_cost`, `adjust_vect_cost_per_loop`, and `finish_cost`.
- Key transient structures:
  per-basic-block vectors of `stmt_point`, per-basic-block live-range maps `tree -> <start,end>`, the `memrefs` set used to avoid double-counting address costs, and `vinfo_slp_map`, which recovers SLP metadata during later analysis.

## Control flow

The implementation has three major control-flow regions.

First, statement-cost collection:

- `add_stmt_cost` starts from `targetm.vectorize.builtin_vectorization_cost`.
- It remembers the `stmt_vec_info` to `slp_tree` mapping, performs one-time loop analysis, tracks estimated unrolled VLS statement counts, and delegates RVV-specific refinements to `adjust_stmt_cost`.
- `adjust_stmt_cost` adds scalar-to-vector or vector-to-scalar transfer costs, adds segment-permute overhead for grouped loads/stores, charges extra address-generation work for certain unit-stride accesses, and finally scales vector statement cost by LMUL for VLA modes.

Second, live-range and LMUL analysis:

- `compute_local_program_points` walks vectorized statements in each loop basic block and assigns dense local program points, including pattern statements.
- `compute_local_live_ranges` builds per-block live intervals for vectorized defs and uses, tracks biggest and smallest modes, and handles grouped lane operations specially.
- `update_local_live_ranges` extends ranges across PHIs and introduces synthetic temporaries for gathers, scatters, and permutation masks that are not explicit in the original gimple.
- `compute_live_ranges_and_lmul` combines those steps and derives an LMUL either from estimated vector factor or from conversion ratios when `RVV_CONV_DYNAMIC` is active.
- `has_unexpected_spills_p` converts the live intervals into an estimated maximum live vector-register count and flags candidates that exceed `V_REG_NUM`.

Third, loop-level candidate selection:

- `record_potential_vls_unrolling` detects VLA cases where a VLS candidate could be fully unrolled because the VLS iteration count is compile-time known and small enough.
- `better_main_loop_than_p` uses the unrolling heuristic, conversion-driven LMUL matching, unexpected-spill detection, and the known-NITERS versus unknown-NITERS distinction to choose between competing loop candidates.
- `adjust_vect_cost_per_loop` adds loop-length-control cost when middle-end accounting would otherwise miss it.
- `finish_cost` runs the final spill and loop-level adjustments, then delegates back to the generic `vector_costs` finalizer.

## Dependencies

- Includes a broad slice of GCC middle-end infrastructure: CFG, loops, gimple, SSA, vectorizer internals, RTL, dominance, and data-reference analysis.
- Uses RISC-V backend helpers such as `riscv_vla_mode_p`, `riscv_vls_mode_p`, `riscv_get_v_regno_alignment`, `get_vlmul`, `BYTES_PER_RISCV_VECTOR`, and target CPU cost tables from `get_vector_costs()`.
- Depends on vectorizer metadata like `LOOP_VINFO_*`, `STMT_VINFO_*`, `DR_GROUP_*`, `SLP_TREE_*`, and vector-factor helpers.
- Calls `targetm.vectorize.builtin_vectorization_cost`, so it layers target-independent base pricing with RVV-specific refinements rather than replacing the generic hook outright.

## Integration points

- Integrates directly with GCC’s profitability analysis by implementing the `vector_costs` virtual interface for RISC-V.
- Influences final vector-mode selection, including whether GCC prefers VLA or VLS code generation and which LMUL-sized loop variant wins.
- Uses post-dominator information to approximate live vector SSA pressure from both auto-vectorized code and explicit RVV typed values already present in the function.
- Couples segmented load/store costing and permutation-temporary modeling to RVV backend lowering strategies, so cost decisions track code-shape choices made later in expansion.

## Risks

- The live-range model is intentionally conservative and local to basic blocks. It can prefer smaller LMUL values even when scheduling or global allocation would make a larger LMUL safe.
- Synthetic temporaries for gather/scatter and permutation handling are heuristic. Missing one underestimates pressure; charging too many over-penalizes RVV.
- Uniform LMUL cost scaling is simple but blunt; it may not match real hardware behavior across all microarchitectures.
- The `memrefs` deduplication logic avoids repeated address-cost charges, but its correctness depends on recognizing equivalent address expressions consistently.
- Candidate comparison combines several orthogonal heuristics. Interactions between unrolling preference, spill detection, and unknown-NITERS handling are a plausible regression surface.

## Test/build signals

- `-fdump-tree-vect` style dumps should show the computed program points, live ranges, maximum live V registers, and loop-comparison reasoning when vectorizer dumping is enabled.
- Good regression tests include conversion loops, segmented loads/stores, gather/scatter patterns, loops with explicit RVV types, and known-NITERS cases that can flip between VLA and VLS.
- Miscompares in chosen vector mode, LMUL, or loop form are more likely than hard build failures, so profitability and assembly-shape tests matter as much as correctness tests.
- Build failures would usually come from GCC API drift in vectorizer internals, dominance APIs, or target cost-table structures.

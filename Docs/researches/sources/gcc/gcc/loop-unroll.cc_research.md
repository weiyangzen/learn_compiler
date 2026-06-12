# Research: sources/gcc/gcc/loop-unroll.cc

## Purpose
This file implements RTL loop unrolling for innermost loops. It decides whether a loop should be fully/mostly unrolled when the trip count is constant, runtime-computable, or unknown-but-heuristically-worthwhile, then rewrites CFG and RTL accordingly. It also integrates two optional follow-on optimizations during duplication: induction-variable splitting and accumulator expansion.

## Important APIs/Data Structures
- Exported entrypoints:
  - `unroll_loops(int)` orchestrates decision making and transformation for all loops.
  - `split_edge_and_insert(edge, rtx_insn *)` is a reusable helper for inserting prebuilt RTL sequences on a CFG edge.
- Planning state on `loop->lpt_decision`:
  - `LPT_NONE`
  - `LPT_UNROLL_CONSTANT`
  - `LPT_UNROLL_RUNTIME`
  - `LPT_UNROLL_STUPID`
- Analysis/optimization bookkeeping:
  - `struct iv_to_split`: records a BIV-containing instruction, the original IV register, a generated base register, and the step.
  - `struct var_to_expand`: records accumulator expansion candidates, generated expansion registers, the accumulation opcode, and reuse state.
  - `struct opt_info`: owns hash tables and linear lists for IV splitting and variable expansion, plus CFG anchors like `first_new_block`, `loop_exit`, and `loop_preheader`.
- Major internal routines:
  - decision:
    - `decide_unrolling`
    - `decide_unroll_constant_iterations`
    - `decide_unroll_runtime_iterations`
    - `decide_unroll_stupid`
  - execution:
    - `unroll_loop_constant_iterations`
    - `unroll_loop_runtime_iterations`
    - `unroll_loop_stupid`
  - optimization sidecar:
    - `analyze_insns_in_loop`
    - `apply_opt_in_copies`
    - `opt_info_start_duplication`
    - `free_opt_info`
    - `analyze_iv_to_split_insn`
    - `analyze_insn_to_expand_var`
    - `expand_var_during_unrolling`
    - `insert_var_expansion_initialization`
    - `combine_var_copies_in_loop_exit`

## Control Flow
1. `unroll_loops(flags)` first calls `decide_unrolling(flags)`.
2. `decide_unrolling` walks loops from innermost outward, rejects loops that are user-disabled, size-optimized, non-duplicable, or non-innermost, computes instruction counts, and tries three strategies in priority order:
   - constant-iteration unrolling
   - runtime-trip-count unrolling
   - heuristic “stupid” unrolling
3. `decide_unroll_constant_iterations` queries `get_simple_loop_desc`, requires `simple_p`, `const_iter`, and no assumptions, applies size thresholds from unroll params and `targetm.loop_unroll_adjust`, then picks a factor that minimizes copied body count while preserving most of the unrolling win.
4. `unroll_loop_constant_iterations` optionally pre-analyzes IV-splitting / accumulator-expansion opportunities, peels iterations needed to align the final loop shape, duplicates the body with `duplicate_loop_body_to_header_edge`, applies optimization rewrites to copies, updates exit probabilities and iteration metadata, and removes obsolete edges.
5. `decide_unroll_runtime_iterations` also relies on `get_simple_loop_desc`, but rejects constant-trip loops and requires that trip count be computable at runtime without assumptions. It further forces the chosen unroll factor to a power of two.
6. `unroll_loop_runtime_iterations` materializes code that computes `niter % (max_unroll + 1)`, inserts that code on the preheader edge, peels/dispatches the remainder through switch-like control flow built with `compare_and_jump_seq` and `split_edge_and_insert`, duplicates the main body, updates dominators and profile data, and applies copy-local optimizations.
7. `decide_unroll_stupid` is a fallback heuristic for loops with unknown useful trip counts; it is more conservative because it keeps the exit tests and mainly trades code size for possible ILP/sequentiality gains.
8. `unroll_loop_stupid` duplicates the loop body by the chosen heuristic factor and optionally runs the same IV/accumulator optimizations on the copies.
9. `analyze_insns_in_loop` is the prepass for sidecar optimizations. It calls `iv_analysis_loop_init(loop)`, scans dominated loop blocks, records BIV-using instructions for splitting, and optionally records single-use accumulators suitable for variable expansion when the loop has a simple exit block to merge into.
10. `apply_opt_in_copies` is run after duplication. It maps each copied basic block back to its original, computes a copy delta, initializes per-IV base variables, rewrites copied IV computations as `base + delta * step`, expands accumulators into additional pseudos, initializes those pseudos in the preheader, and combines them in the loop-exit block.
11. After all loops are transformed, `unroll_loops` recomputes dominators and repairs loop structure if any loop changed, then calls `iv_analysis_done`.

## Dependencies
- Loop analysis/manipulation:
  - `cfgloop.h`
  - `loops_list`
  - `can_duplicate_loop_p`
  - `duplicate_loop_body_to_header_edge`
  - `loop_preheader_edge`
  - `loop_latch_edge`
  - `fix_loop_structure`
  - `num_loop_insns`
  - `average_num_loop_insns`
- IV/trip-count analysis from `loop-iv.cc`:
  - `get_simple_loop_desc`
  - `biv_p`
  - `iv_analyze_result`
  - `iv_analysis_loop_init`
  - `iv_analysis_done`
- CFG/RTL utilities:
  - `split_edge`
  - `remove_path`
  - `emit_insn_after`
  - `start_sequence` / `end_sequence`
  - `force_operand`
  - `do_compare_rtx_and_jump`
  - `expand_simple_binop`
- Profiling/dominance support:
  - `update_loop_exit_probability_scale_dom_bbs`
  - `update_br_prob_note`
  - `calculate_dominance_info`
  - profile-count/probability helpers
- Parameter and target hooks:
  - `param_max_unrolled_insns`
  - `param_max_average_unrolled_insns`
  - `param_max_unroll_times`
  - `param_max_variable_expansions`
  - `targetm.loop_unroll_adjust`

## Integration Points
- `loop-unroll.h` exposes `unroll_loops` and `split_edge_and_insert` for use by the RTL loop pass pipeline and helper callers.
- The file is a primary consumer of `loop-iv.cc` trip-count and BIV analysis, making the two files tightly coupled.
- The optional IV-splitting and variable-expansion rewrites mutate duplicated RTL in ways later RTL optimizers and register allocation must accept.
- CFG repair, dominance recomputation, profile updates, and edge removal make this pass a central structural transform in the RTL loop pipeline.

## Risks
- Correctness depends on exact agreement between simple-loop analysis and rewrite strategy. A false-positive `simple_loop_desc` or stale trip-count expression would produce invalid peeling/unrolling.
- Runtime unrolling constructs nontrivial control flow and relies on the assumption that inserted initialization/jump sequences do not themselves introduce unsupported CFG patterns. The comment in `split_edge_and_insert` explicitly acknowledges a theoretical but unhandled control-flow case.
- `apply_opt_in_copies` maps copy blocks back to originals using duplication metadata in `bb->aux` and `get_bb_original`. If duplication metadata changes, IV/accumulator rewrites could target the wrong instructions.
- IV splitting deliberately strips `REG_EQUAL` notes because updating them safely is hard. That is a sign of fragile interaction with DF rescanning and debug/value tracking.
- Variable expansion is only enabled in a narrow CFG shape because it needs a clean place to initialize and merge expansions. If those assumptions are violated, profitability and correctness both suffer.

## Test/Build Signals
- The file has extensive dump messaging for eligibility and chosen factors, which suggests RTL dump tests are expected to exercise the decision tree.
- It explicitly recalculates dominators and repairs loop structure after changes, indicating GCC’s internal CFG verification is an important correctness backstop.
- Because it is parameter-driven and uses profile information, regression tests that vary unroll params, profile-guided builds, and loop-shape corner cases are the most relevant signals for stability.

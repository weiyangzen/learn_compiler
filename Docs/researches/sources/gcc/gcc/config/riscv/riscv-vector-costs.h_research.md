# Research: sources/gcc/gcc/config/riscv/riscv-vector-costs.h

## Purpose

This header declares the RISC-V-specific vectorization cost model used by GCC’s vectorizer for RVV loops. It extends the generic `vector_costs` interface with RVV-aware loop comparison, per-statement cost adjustment, dynamic LMUL analysis, spill prediction, and VLA-versus-VLS heuristics.

## Important APIs/data structures

- `stmt_point` records a vectorized statement’s local program point together with its `gimple *` and `stmt_vec_info`. It is the basic unit for live-range analysis.
- `cost_type_enum` distinguishes scalar costing, VLA vector costing, and VLS vector costing.
- `pair` is the live-range interval type `<start, end>`.
- `class costs : public vector_costs` is the core API surface. It overrides:
  `better_main_loop_than_p`, `add_stmt_cost`, and `finish_cost`.
- Persistent state inside `costs` includes:
  `m_cost_type`, `m_unrolled_vls_niters`, `m_unrolled_vls_stmts`, `memrefs`, `vinfo_slp_map`, `m_has_unexpected_spills_p`, `m_computed_lmul_from_conv`, and `m_biggest_mode_for_conv`.
- Analysis helpers are split into loop-level phases:
  `analyze_loop_vinfo`, `record_lmul_spills`, `record_potential_vls_unrolling`, `record_potential_unexpected_spills`, `compute_conversion_dynamic_lmul`, live-range builders, LMUL calculators, cleanup helpers, and per-loop/per-statement cost adjusters.

## Control flow

The intended lifecycle is:

- Construction sets `m_cost_type` from the candidate vector mode.
- `add_stmt_cost` is called repeatedly while the vectorizer prices statements. It records SLP associations, runs one-time loop analysis, and applies RVV-specific cost adjustments.
- `finish_cost` runs after statement costing and triggers whole-loop adjustments such as spill heuristics and loop-length accounting.
- When the vectorizer compares candidate loops or vector modes, `better_main_loop_than_p` uses the stored analysis state to prefer VLS unrolling opportunities, reject spill-prone LMUL choices, or respect conversion-driven LMUL targets.

The live-range path is deliberately decomposed: collect local program points, derive local live ranges, update them for PHIs and implicit temporary vectors, compute LMUL consequences, and finally clean temporary maps.

## Dependencies

- Inherits from GCC’s generic `vector_costs` and consumes `vec_info`, `loop_vec_info`, `stmt_vec_info`, `slp_tree`, `tree`, `machine_mode`, `basic_block`, `gimple`, `hash_map`, and `hash_set`.
- Depends on loop-vectorizer concepts such as vector factors, statement relevance, SLP nodes, and per-loop length-control metadata.
- Uses RISC-V backend concepts including LMUL, vector register pressure, and VLA versus VLS mode distinctions.

## Integration points

- Acts as the RVV target-specific implementation that the vectorizer calls during profitability analysis.
- Shares `stmt_vec_info` to `slp_tree` associations with the statement-costing path so later live-range analysis can recover vectorization structure.
- Feeds loop-candidate selection through `better_main_loop_than_p`, making this class part of the final decision between scalar, VLA, VLS, and alternative LMUL vectorizations.
- Cooperates with backend cost tables and target hooks through the implementation in `riscv-vector-costs.cc`.

## Risks

- The object is stateful across a costing session. Incorrect initialization or reuse would poison later loop comparisons.
- Live-range heuristics are only locally precise within basic blocks, so the interface exposes analysis that is intentionally approximate and can bias profitability decisions.
- `vinfo_slp_map` and `memrefs` must track the exact statements seen during costing; missing entries reduce analysis fidelity.
- The API surface mixes per-statement and whole-loop reasoning, which makes ordering assumptions important.

## Test/build signals

- Header-level failures would appear as override mismatches against `vector_costs` or missing type declarations from GCC vectorizer headers.
- Functional confidence comes from vectorizer tests that compare chosen vector modes, LMUL values, and VLA/VLS selection under `-fdump-tree-vect` or similar dumps.
- Spill-sensitive loops, segmented memory operations, and conversion-heavy loops are the best regression targets because they exercise the RVV-specific analysis paths declared here.

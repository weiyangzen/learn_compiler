# Research: sources/gcc/gcc/config/riscv/riscv-avlprop.cc

## Purpose
Implements a pre-register-allocation RTL SSA optimization pass that propagates non-VLMAX AVL values into RVV instructions that were originally using VLMAX, mainly to reduce scalar register pressure and redundant `vsetvl` traffic.

## Important APIs/data structures
- `enum avlprop_type` with current mode `AVLPROP_VLMAX_TA`.
- Helpers `avl_can_be_propagated_p`, `vlmax_ta_p`, `simplify_replace_avl`, and `simplify_replace_vlmax_avl`.
- `class pass_avlprop`, especially `m_candidates` and `m_avl_propagations`.
- Key analysis methods `get_preferred_avl`, `get_vlmax_ta_preferred_avl`, and `get_nonvlmax_avl`.

## Control flow
The pass initializes dominance, DF, and RTL SSA state, walks real RVV insns in reverse BB order to collect VLMAX tail-agnostic candidates, then iteratively computes preferred propagated AVL values until the map stabilizes. It finally rewrites matching RTL patterns in place and, for fixed-ZVL targets, can also simplify untouched VLMAX cases into immediate AVL constants when the mode’s element count is statically known.

## Dependencies
Depends on RTL SSA infrastructure, dominator info, DF, RVV attribute helpers (`get_sew`, `get_vlmul`, `tail_agnostic_p`, `has_vl_op`, `imm_avl_p`), and generated pattern constructors like `gen_pred_fault_load`.

## Integration points
Runs as an RTL optimization pass in the RISC-V backend before the later VSETVL handling. It specifically targets auto-vectorized RVV code and assumes the generic vectorizer plus RVV lowering conventions used by the port.

## Risks
Correctness depends on subtle dataflow conditions: same ratio, dominating AVL definitions, no unsafe gather/slide/compress semantics, and no tail-dependent merge behavior. Any mistake here changes vector length semantics rather than just performance.

## Test/build signals
There are detailed dump hooks but no self-tests. Useful signals are RVV regression tests that inspect `vsetvl` count, preserved semantics on gather/slide/compress cases, and no RTL validation failures after pattern rewrites.

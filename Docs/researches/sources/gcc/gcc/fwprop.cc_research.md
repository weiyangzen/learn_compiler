# Research: sources/gcc/gcc/fwprop.cc

## Purpose
`fwprop.cc` implements GCC's RTL SSA-based forward propagation passes `fwprop1` and `fwprop2`. Its job is to push single-definition values into downstream uses, simplify resulting RTL, improve addressing modes, eliminate unnecessary subregs and copy chains, and optionally limit propagation to address-related cases in loops.

## Important APIs/data structures
- `rtl_ssa::function_info`, `insn_info`, `use_info`, `set_info`, `def_info`, and `use_array` provide the SSA graph and instruction/use bookkeeping that the pass traverses and mutates.
- `fwprop_propagation : insn_propagation` specializes substitution logic with profitability flags (`CHANGED_MEM`, `CONSTANT`, `PROFITABLE`), MEM validation via `check_mem`, and simplification classification via `classify_result`.
- GCC RTL helpers such as `single_set`, `simple_regno_set`, `recog`, `change_is_worthwhile`, `find_reg_note`, `set_unique_reg_note`, `contains_mem_rtx_p`, and `contains_paradoxical_subreg_p` decide whether a transformed instruction remains recognizable and worthwhile.
- CFG/loop/DF services such as `calculate_dominance_info`, `loop_optimizer_init`, `df_analyze`, `cleanup_cfg`, and `delete_trivially_dead_insns` are used to prepare analysis state and clean up after transformations.

## Control flow
- `gate_fwprop` enables the pass when optimization is active and `flag_forward_propagate` is set.
- `fwprop(bool fwprop_addr_p)` initializes dominance, loop, DF, and RTL SSA state in `fwprop_init`, then walks all optimizable and debug instructions, attempting propagation through `fwprop_insn`, using a worklist to revisit instructions that changed.
- `fwprop_insn` iterates each SSA use in an instruction and decides whether to allow full propagation or restrict address propagation inside loops, based on `fwprop_addr_p` and address-use classification.
- `forward_propagate_into` is the main eligibility filter: it rejects read-write uses, artificial defs, multireg defs, asm defs, volatile sources, problematic loop crossings, and non-local gotos, then calls `forward_propagate_and_simplify` or `forward_propagate_subreg`.
- `try_fwprop_subst` builds an SSA change attempt, makes source uses available across blocks when needed, merges new uses, restricts motion, and then tries either pattern substitution (`try_fwprop_subst_pattern`) or REG_EQUAL/REG_EQUIV note substitution (`try_fwprop_subst_notes`).
- `try_fwprop_subst_pattern` applies `fwprop_propagation`, validates profitability/recognizability, optionally falls back to synthesizing `REG_EQUAL` notes when full substitution fails but folds to constants, updates notes, confirms the change group, and records the instruction change in RTL SSA.
- `forward_propagate_subreg` handles paradoxical subregs and extend/subreg pairs specially, allowing simplifications such as replacing lowpart subregs of extends with the original register when safe.
- `fwprop_done` finalizes loop state, applies pending SSA updates, frees dominance info, cleans CFG, destroys the SSA object, deletes trivially dead instructions, and reports `num_changes`.

## Dependencies
- Core GCC backend headers: `rtl.h`, `rtlanal.h`, `backend.h`, `target.h`.
- Dataflow and SSA: `df.h`, `rtl-ssa.h`.
- CFG and loop management: `cfgrtl.h`, `cfgcleanup.h`, `cfgloop.h`.
- Pass infrastructure: `tree-pass.h`, `rtl-iter.h`.
- Target hooks: `targetm.mode_rep_extended`, `address_cost`, `load_extend_op`.

## Integration points
- Exposes two RTL pass factories: `make_pass_rtl_fwprop` for full propagation (`fwprop1`) and `make_pass_rtl_fwprop_addr` for address-focused propagation (`fwprop2`).
- Relies on global per-function state via `crtl->ssa`, DF, dominance, and loop descriptors, so it slots into GCC’s RTL pass pipeline rather than acting as a standalone transform.
- Feeds later RTL passes by simplifying instructions, adding `REG_EQUAL` notes, and creating dead code opportunities that `delete_trivially_dead_insns` and later cleanup passes can exploit.

## Risks
- Profitability is heuristic. The file explicitly carries legacy restrictions and comments noting places where the implementation is conservative or behavior-preserving rather than ideal, so pass ordering and missed optimizations are a real maintenance concern.
- Address propagation is safety-sensitive: invalid MEM addresses, frame/arg pointer rewrites, and loop-local address expansion can all hurt correctness or code quality if the checks in `check_mem`, `can_simplify_addr`, and loop gating regress.
- REG_EQUAL fallback is delicate around `HIGH`/`LO_SUM` and paradoxical subregs; incorrect note synthesis could mislead later optimizers.
- The pass mutates RTL and SSA simultaneously, so failing to keep `new_uses`, motion restrictions, and `crtl->ssa->change_insn` aligned would corrupt downstream analysis.

## Test/build signals
- Pass names `fwprop1` and `fwprop2` and timer id `TV_FWPROP` are the build-time registration signals that this file participates in the RTL pipeline.
- Extensive `dump_file` / `TDF_DETAILS` logging provides runtime tracing for propagation decisions, failures, and note synthesis.
- There are no selftests in this file; validation is driven by GCC’s RTL optimization tests, instruction recognition success through `recog`, and post-pass cleanup not tripping CFG/SSA invariants.

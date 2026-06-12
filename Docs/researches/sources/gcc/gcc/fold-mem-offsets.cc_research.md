# Research: sources/gcc/gcc/fold-mem-offsets.cc

## Purpose
This file implements the late RTL `fold_mem_offsets` pass. The pass eliminates or simplifies constant address-calculation instructions by propagating their constant offsets into memory load/store addresses when the target accepts the resulting addressing mode.

## Important APIs/Data Structures
- `pass_data_fold_mem` describes the RTL pass metadata, including the pass name `fold_mem_offsets` and `TODO_df_finish` cleanup.
- `class pass_fold_mem_offsets : public rtl_opt_pass` gates on `flag_fold_mem_offsets && optimize >= 2` and implements `execute`.
- `fold_mem_info` records a bitmap of foldable instructions and the `HOST_WIDE_INT added_offset` each root memory instruction would receive.
- `fold_info_map` maps root `rtx_insn *` memory instructions to `fold_mem_info`.
- Global bitmaps `can_fold_insns`, `candidate_fold_insns`, and `cannot_fold_insns` track analysis reachability, valid fold candidates, and invalid folds.
- Helpers include `get_single_def_in_bb`, `get_uses`, `fold_offsets_1`, `fold_offsets`, `get_fold_mem_root`, `do_analysis`, `do_fold_info_calculation`, `do_check_validity`, `compute_validity_closure`, `do_commit_offset`, and `do_commit_insn`.

## Control Flow
The pass runs per function after checking that CFG edge density is not too high for useful data-flow analysis. It enables DF use-def and def-use chains, initializes the global bitmaps, and then processes each basic block independently.

For each basic block, phase 1 scans memory roots with `do_analysis`. `get_fold_mem_root` recognizes loads/stores whose memory address is either a base register or `base + const`; analysis then walks reaching definitions through `fold_offsets`, accepting only same-BB, single-definition, regular-use chains. `fold_offsets_1` recognizes offset-propagating RTL forms such as `PLUS`, `MINUS`, `NEG`, `MULT` by constant, `ASHIFT` by constant, register moves, and `CONST_INT`.

Phase 2 computes each root memory instruction's prospective added offset and validates the temporary address with `insn_invalid_p` and `memory_address_addr_space_p`. Invalid results are propagated into `cannot_fold_insns`; valid ones enter `candidate_fold_insns`.

Phase 3 computes a bounded validity closure, then updates accepted memory addresses and rescans changed instructions. Phase 4 replaces folded add/constant instructions with simple moves or zero constants where needed and deletes the original instruction. The pass reports `Number of folded instructions` through `statistics_counter_event`.

## Dependencies
- RTL and pass-manager infrastructure: `rtl_opt_pass`, `pass_data`, `rtx_insn`, `rtx`, `single_set`, `PATTERN`, `SET_SRC`, `SET_DEST`, `INSN_CODE`, and `recog`.
- Data-flow infrastructure: `df_set_flags`, `df_chain_add_problem`, `df_analyze`, DF ref chains, `df_insn_rescan`, instruction LUIDs, and block ownership.
- Target and recognizer hooks: `insn_invalid_p`, `memory_address_addr_space_p`, `GENERAL_REGS`, `fixed_regs`, `global_regs`, and `reg_class_contents`.
- CFG iteration macros such as `FOR_ALL_BB_FN` and `FOR_BB_INSNS`.
- Diagnostics, dumps, and options: `warning`, `dump_file`, `TDF_DETAILS`, `flag_expensive_optimizations`, and `flag_fold_mem_offsets`.

## Integration Points
- The pass is created by `make_pass_fold_mem_offsets` for the GCC RTL pass pipeline.
- It intentionally runs before hard register propagation because it can introduce register moves that later passes are expected to clean up.
- It integrates with target addressing constraints by validating every changed memory instruction before committing.
- Dump output and statistics provide optimization observability for pass debugging and performance tracking.

## Risks
- The transformation is only safe within the single-basic-block, single-reaching-definition model; relaxing those checks risks propagating offsets across ambiguous data flow.
- `get_uses` rejects irregular uses, note refs, cross-BB uses, and uses before defs. Missing an irregular case could delete an instruction still needed elsewhere.
- Address validation mutates the instruction temporarily and restores it; any missed restoration of address or `INSN_CODE` would corrupt RTL.
- Validity is transitive across overlapping fold sets. If `compute_validity_closure` stops before convergence, it abandons commits for that block, which is safe but may lose optimization.
- `do_commit_insn` assumes folded instructions match the recognized add/constant patterns; extending recognized forms requires extending commit logic.

## Test/Build Signals
- Build signal: the file depends on RTL, DF, recognizer, and pass-manager headers, so compiler bootstrap catches API drift.
- Dump signal: `-fdump-rtl-fold_mem_offsets-details` should show roots, propagation markings, changed offsets, and folded instructions.
- Optimization signal: target tests should show constant adds disappearing and equivalent offsets appearing in loads/stores.
- Safety tests should include invalid addressing modes, stores that mention the address register in the stored value, debug insns, cross-BB uses, global/fixed registers, frame-related insns, and dense CFG bailout diagnostics.

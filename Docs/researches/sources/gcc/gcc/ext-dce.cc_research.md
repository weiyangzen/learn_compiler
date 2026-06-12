# Research: sources/gcc/gcc/ext-dce.cc

## Purpose
`ext-dce.cc` implements the RTL dead zero/sign extension elimination pass. It tracks liveness at a coarse bit-group granularity and rewrites extensions to `SUBREG`s, shift-pair extensions to moves, or selected chained narrow operations to wider-mode operations when the extended bits are not read.

## Important APIs/Data Structures
- Global analysis state: `livein`, `all_blocks`, `livenow`, `changed_pseudos`, and `modify`.
- Promotion state: `promotion_candidate_info`, `promotion_candidates`, `promotable_dests`, `consumed_by_candidate`, `copy_info`, and `promotion_copies`.
- Bit-group helpers: `group_limit`, `make_reg_live`, and `carry_backpropagate`.
- Main transfer helpers: `ext_dce_process_sets`, `ext_dce_process_uses`, `ext_dce_process_bb`, `ext_dce_rd_transfer_n`.
- Rewrite helpers: `ext_dce_try_optimize_extension`, `ext_dce_try_optimize_rshift`, `ext_dce_record_promotion_candidate`, `ext_dce_promote_chained_candidates`.
- Pass entry points: `ext_dce_execute` and `make_pass_ext_dce`.

## Control Flow
`ext_dce_execute` first checks a memory budget based on basic blocks and register count, clears harmful `SUBREG_PROMOTED_VAR_P` cases, runs `df_analyze`, and initializes bitmaps. It then runs a backward `df_simple_dataflow` pass to convergence without modification, flips `modify`, and runs again so the final transfer walk can perform transformations.

For each block, `ext_dce_process_bb` scans instructions in reverse. It removes destination bit groups from `livenow`, records live-out set bits in a temporary bitmap, then walks uses to propagate required bits back to source registers. When only low bits are live, it may replace sign/zero extensions with `SUBREG`, optimize left/right shift extension pairs, or defer operation promotion until chained candidates are known. After the modifying pass, it resets affected promoted-subreg state and releases the analysis data.

## Dependencies
- RTL and CFG infrastructure: `rtl.h`, `rtl-iter.h`, `cfganal.h`, `cfgrtl.h`, `df.h`, `recog.h`, `emit-rtl.h`.
- Expression emission through `expr.h` for `emit_move_insn`.
- Diagnostic and debug-counter support through `diagnostic-core.h` and `dbgcnt.h`.
- Target properties such as `SHIFT_COUNT_TRUNCATED`, register counts, global registers, and mode sizes.

## Integration Points
- Registered as RTL pass `"ext_dce"` with gate `flag_ext_dce && optimize > 0`.
- Uses GCC's simple dataflow engine and DF liveness exit-use information.
- Rewrites RTL through `validate_change`, `emit_insn_after`, and `delete_insn`, then marks affected pseudos for later promoted-subreg repair.
- Dumps before/after details through `dump_file` and can be bisected with the `ext_dce` debug counter.

## Risks
- The pass tracks only four bit groups per register, so unsupported modes, vector values, wide values, and skipped destinations must conservatively mark more bits live.
- Incorrect `SUBREG_PROMOTED_VAR_P` handling can make later RTL consumers believe a value is still sign/zero extended when it is not.
- Shift-pair optimization currently looks only at the previous real instruction, so it is intentionally narrow but sensitive to RTL shape.
- Chained promotion is delayed to avoid known regressions from standalone promotions on targets where sign extension is free.
- The dataflow transfer only widens block live-in sets to guarantee convergence; overly aggressive narrowing would risk non-convergence or wrong-code.

## Test/Build Signals
- Build signals include successful compilation of the `ext_dce` pass and registration via `make_pass_ext_dce`.
- Functional signals should come from target RTL tests where redundant `sign_extend`/`zero_extend` instructions disappear without changing output.
- Debugging signals include `-fdump-rtl-ext_dce` messages and `dbg_cnt(ext_dce)` bisection.
- Stress cases should cover calls, nonlocal gotos, hard registers, promoted subregs, shift-pair extensions, and chained arithmetic promotions.

# Research: sources/gcc/gcc/dse.cc

## Purpose
`dse.cc` implements GCC's RTL dead store elimination pass. It combines three strategies described in the file header: local elimination using cselib-based forward scanning, global elimination for invariant/frame-relative addresses via backward dataflow, and post-reload spill-slot cleanup. The pass is exposed twice as `dse1` and `dse2`, both routed through `rest_of_handle_dse`.

## Important APIs/data structures
- `store_info`: per-store record capturing whether the access is a real set or clobber, canonicalized memory/address, offset/width, cselib or invariant base identity, byte-liveness state, optional stored RHS/constant RHS, and a `redundant_reason` for same-value elimination.
- `read_info_type`: per-read record for globally trackable loads, with `group_id`, offset/width, and the original `mem`.
- `insn_info_type`: per-insn summary used across all stages, including delete eligibility, read wildness flags, spill/frame sensitivity, linked lists of stores/reads, live fixed registers, and reverse traversal links.
- `group_info`: canonical bucket for invariant memory bases; owns base-level bitmaps (`store1_*`, `store2_*`, `escaped_*`, `group_kill`) plus offset-to-bit-position maps for global DSE.
- `dse_bb_info_type`: per-basic-block container for reverse-linked insn summaries and the global dataflow bitmaps `gen`, `kill`, `in`, `out`, plus liveness scratch state.
- Pass entry points: `make_pass_rtl_dse1`, `make_pass_rtl_dse2`, and `rest_of_handle_dse`.
- Core helpers: `canon_address`, `record_store`, `check_mem_read_rtx`, `replace_read`, `scan_stores`, `scan_reads`, `dse_step0` through `dse_step7`.

## Control flow
The pass is explicitly staged:

1. `dse_step0` initializes obstacks, bitmap pools, alias analysis, per-function tables, and frame-death policy (`stores_off_frame_dead_at_return`).
2. `dse_step1` scans each RTL basic block forward. `scan_insn` records candidate stores through `record_store`, tracks reads through `check_mem_read_rtx`, uses cselib to canonicalize varying addresses, locally deletes overwritten stores, optionally rewrites loads via `replace_read`, and handles calls, `memset`, volatile accesses, and block exits.
3. `dse_step2_init` and `dse_step2` decide whether any invariant-base offsets are worth global processing, assign bitmap positions to qualifying byte offsets, and derive `kill_on_calls`.
4. `dse_step3` builds block transfer functions. `scan_stores` populates `gen`; `scan_reads` populates `kill` and removes globally dead candidates; exit blocks seed frame-related kills for stores dead at return.
5. `dse_step4` solves the backward bitmap problem with `df_simple_dataflow`, using custom confluence and transfer functions that treat missing bitmaps as logical all-ones in some cases.
6. `dse_step5` walks blocks backward and deletes globally provable dead stores by checking that every tracked byte of a store is live in the current bitmap state.
7. `dse_step6` removes later stores that write the same value as an earlier surviving store (`redundant_reason` path).
8. `dse_step7` releases obstacks, pools, tables, alias analysis state, and scratch bitmaps.

`rest_of_handle_dse` wraps these stages with DF setup, optional EH-edge cleanup before and after deletions, and dump statistics.

## Dependencies
- RTL/middle-end infrastructure: `rtl.h`, `emit-rtl.h`, `recog.h`, `cfgrtl.h`, `rtl-iter.h`, `calls.h`.
- Dataflow and liveness: `df.h`, `df_simple_dataflow`, `DF_LR_*`, forward simulation helpers.
- Alias and canonicalization: `alias.h`, `canon_rtx`, `canon_true_dependence`, `canon_output_dependence`, `cselib.h`.
- Pass framework: `tree-pass.h`, `rtl_opt_pass`, `pass_data`.
- Debug/dump infrastructure: `dump_file`, `dump_flags`, `TDF_DETAILS`.
- Target and reload-sensitive behavior: `target.h`, `optabs.h`, `expmed.h`, `reload_completed`, fixed-register and frame-pointer conventions.

## Integration points
- Invoked as two RTL passes, `dse1` and `dse2`, gated by `optimize > 0`, `flag_dse`, and `dbg_cnt`.
- Consumes DF notes and liveness, and can request `DF_LR_RUN_DCE` before global processing.
- Uses GCC dump streams for detailed tracing and pass summaries.
- Interacts with CFG cleanup by purging dead EH edges when deleting trapping MEMs.
- Relies on reload/calling-convention facts for special-case handling of spill slots, sibling calls, frame-related stores, and auto-inc/dec splitting.

## Risks
- Memory usage is a known concern: the file comments mention multi-GB bitmap growth; active local stores are capped with `param_max_dse_active_local_stores`.
- Correctness depends on subtle alias/canonicalization behavior. When `canon_address` fails or accesses are volatile/barrier-like, the code falls back to conservative wild-read handling.
- `replace_read` intentionally defers final operand replacement because cselib cannot be updated mid-block for new pseudos; this is correct but fragile.
- Frame-related elimination is disabled for variadic functions and constrained by reload state and calling convention assumptions.
- Block-mode and non-constant-size accesses often force conservative kills, reducing optimization and making reasoning about coverage harder.

## Test/build signals
- The file is wired into GCC's pass manager via `pass_data_rtl_dse1` and `pass_data_rtl_dse2`, so build integration is through normal pass registration.
- It contains extensive `TDF_DETAILS` dump logging intended for regression investigation.
- Runtime safety checks use `dbg_cnt`, `gcc_assert`, and `gcc_checking_assert`.
- No selftests live in this file; validation signals are primarily successful compiler builds and DejaGnu/regression behavior of RTL optimization tests.

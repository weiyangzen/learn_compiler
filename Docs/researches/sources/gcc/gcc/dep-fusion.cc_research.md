# Research: sources/gcc/gcc/dep-fusion.cc

## Purpose
`dep-fusion.cc` implements a 2025-era RTL pass that reorders instructions to place macro-op-fusible def-use pairs adjacent to one another. It uses RTL-SSA rather than older DF chains to identify single-definition, single-nondebug-use relationships that the current target can fuse.

## Important APIs/data structures
- `pass_dep_fusion`: pass class with `gate` and `execute`.
- `pass_data_dep_fusion`: pass metadata, including `TODO_df_finish`.
- Main algorithm objects:
  - `rtl_ssa::function_info`
  - `rtl_ssa::insn_info`
  - `rtl_ssa::set_info`
  - `rtl_ssa::use_info`
  - `rtl_ssa::insn_change`
- Target hook: `targetm.sched.macro_fusion_pair_p`.

## Control flow
The pass gate requires `optimize > 0` and `flag_dep_fusion`. `execute` then short-circuits if the target has no `macro_fusion_pair_p` hook. Otherwise it:
1. Computes dominance info and runs `df_analyze`.
2. Builds `crtl->ssa` as an `rtl_ssa::function_info`.
3. Initializes instruction recognition without volatile constraints.
4. Iterates over nondebug RTL-SSA instructions.

For each instruction, it keeps only optimizable single-def instructions with a concrete `single_set_info`. It then looks for exactly one nondebug instruction use of that def, requires the use instruction to be optimizable, and asks the target hook whether the pair is fusible. If the use is not already immediately after the def, the pass builds an `rtl_ssa::insn_change`, verifies the consumer can move, restricts movement according to SSA constraints, optionally logs to the dump file, then applies the change and marks the consumer with `SCHED_GROUP_P` to keep the fused pair together.

Finally it performs pending SSA updates, runs `cleanup_cfg(0)` if those updates changed the CFG, destroys `crtl->ssa`, restores recognizer state, and frees dominance info.

## Dependencies
- Depends on RTL, DF, RTL-SSA, CFG cleanup, and target scheduling interfaces.
- Includes `print-rtl.h` for dump support and `dbgcnt.h` though this file does not currently call `dbg_cnt`.
- Uses recognition helpers `init_recog_no_volatile` and `init_recog`.

## Integration points
- Registered as an RTL pass through `make_pass_dep_fusion`.
- Integrates tightly with target-specific macro-fusion policy via `targetm.sched.macro_fusion_pair_p`.
- Uses RTL-SSA movement restriction machinery to ensure reordering remains valid.

## Risks
- The pass only handles single-def/single-use cases, so profitable multi-use opportunities are ignored by design.
- Reordering is sensitive to SSA validity and recognizer state; incomplete movement restrictions would create subtle code-motion bugs.
- `SCHED_GROUP_P` affects later scheduler behavior, so mistaken grouping could pessimize or constrain scheduling unexpectedly.

## Test/build signals
- Build-time coverage depends on RTL-SSA and target scheduling hooks being available.
- Dump-file messages under `TDF_DETAILS` provide direct evidence of performed moves.
- The pass advertises `TODO_df_finish`, signaling that DF state must be cleaned after execution.

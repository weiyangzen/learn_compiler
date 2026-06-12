# Research: sources/gcc/gcc/config/avr/avr-passes.def

## Purpose
This file is the AVR backend's pass-registration manifest. It does not implement optimizations itself; instead, it declares where AVR-specific RTL passes are injected into GCC's global pass pipeline and documents why each insertion point matters.

## Important APIs/Data Structures
- The file uses pass-manager macros such as `INSERT_PASS_BEFORE` and `INSERT_PASS_AFTER`.
- Each entry references a GCC pass anchor like `pass_peephole2`, `pass_cprop_hardreg`, `pass_thread_prologue_and_epilogue`, `pass_free_cfg`, `pass_expand`, `pass_combine`, and `pass_split_after_reload`.
- The third argument of each insertion macro names an AVR pass factory product, such as `avr_pass_fuse_add` or `avr_pass_ifelse`, which are implemented in `avr-passes.cc` and created by `make_avr_pass_*` functions.
- The file itself acts as a scheduling table: the ordering relationships are the key data structure.

## Control Flow
- GCC includes this file while building the target pass list for AVR.
- The pass order encoded here is intentional and stage-sensitive:
  - `avr_pass_fuse_add` runs before `peephole2`, then again after `cprop_hardreg`, because late hard-register copy propagation can expose new post-increment opportunities.
  - `avr_pass_pre_proep` runs before threaded prologue/epilogue generation to decide whether GAS-managed ISR prologues are safe.
  - `avr_pass_recompute_notes` runs immediately before `pass_free_cfg`, which the comment identifies as the last viable point to repair notes requiring a valid CFG.
  - `avr_pass_casesi` runs after `expand`, while `casesi` output is still in its original recognizable form.
  - `avr_pass_2moves` and `avr_pass_split_nzb` run after `combine`, targeting combine-specific pathologies.
  - `avr_pass_ifelse` runs before `split_after_reload`, when compare/branch chains can still be consolidated before `REG_CC` splitting.
  - `avr_pass_fuse_move` and `avr_pass_split_after_peephole2` sit between peephole2 instances to exploit scratch registers and cleaner lower-register patterns.
- There is no executable algorithm here beyond ordering; the file's control effect is the order in which other code runs.

## Dependencies
- The manifest depends on the existence of GCC's pass anchor symbols and on the AVR pass names being declared and constructible elsewhere.
- Its comments encode nontrivial assumptions about earlier generic passes like `combine`, `cprop_hardreg`, `expand`, and `peephole2`.
- It relies on GCC's pass-definition inclusion mechanism; this file is meaningful only when consumed by the pass manager build logic.

## Integration Points
- Every pass named here integrates directly with the implementations in `avr-passes.cc`.
- The scheduling choices are tightly coupled to AVR machine-description behavior, especially cases involving `REG_CC`, `casesi`, auto-increment addressing, lower-subreg expansion, and prologue/epilogue generation.
- Comments link this file to other backend code by naming consumers and prerequisites, for example `avr.cc::reg_unused_after`, the `casesi` expander, and the `avr_split_fake_addressing_move`/`avr-fuse-add` interaction.

## Risks
- This file is small but high leverage. Moving a pass earlier or later can silently disable transformations that depend on very specific RTL forms.
- Several comments describe timing-sensitive invariants, such as needing correct CFG for note recomputation or needing unsplit `casesi` sequences immediately after expand. If those assumptions stop holding, the pipeline can regress in code size or correctness.
- Because some passes run multiple times or between generic cleanup phases, accidental duplication or removal would be difficult to notice without RTL dump inspection.
- The file documents known shortcomings of generic passes for AVR, such as `auto_inc_dec` missing cases and combine producing problematic patterns. If those upstream behaviors change, these insertion points may need reevaluation.

## Test/Build Signals
- Build-time signal is indirect: if a referenced AVR pass factory is missing or renamed, pass-list construction will fail.
- Runtime/compiler signal comes from whether the pass order still allows later AVR passes to recognize their expected RTL patterns.
- The dense explanatory comments are themselves a maintenance signal: they describe the reason each insertion point exists, which is the primary guide for validating future changes.
- No tests run from this file directly. Verification depends on AVR GCC regression tests, RTL dumps, and whether downstream assertions in `avr-passes.cc` continue to pass under this schedule.

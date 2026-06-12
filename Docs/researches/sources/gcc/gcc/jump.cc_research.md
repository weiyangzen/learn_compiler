# Research: sources/gcc/gcc/jump.cc

## Purpose
`jump.cc` is GCC's RTL jump utility implementation. The file no longer centers on a classic jump-optimization pass; instead it maintains jump-label metadata, classifies jump patterns, redirects and inverts branches, deletes related unreachable RTL, normalizes barriers, and provides comparison-manipulation helpers used by later RTL passes.

## Important APIs/Data Structures
- Label-maintenance entry points:
  - `rebuild_jump_labels`
  - `rebuild_jump_labels_chain`
  - internal `init_label_info`
  - internal `mark_all_labels`
  - internal `mark_jump_label_1`
  - internal `mark_jump_label_asm`
- Barrier cleanup pass:
  - `cleanup_barriers`
  - `pass_cleanup_barriers`
  - `make_pass_cleanup_barriers`
- Jump classification helpers:
  - `simplejump_p`
  - `condjump_p`
  - `condjump_in_parallel_p`
  - `pc_set`
  - `any_uncondjump_p`
  - `any_condjump_p`
  - `condjump_label`
  - `returnjump_p`
  - `eh_returnjump_p`
  - `onlyjump_p`
  - `jump_to_label_p`
- Comparison utilities:
  - `reversed_comparison_code_parts`
  - `reversed_comparison_code`
  - `reversed_comparison`
  - `reverse_condition`
  - `reverse_condition_maybe_unordered`
  - `swap_condition`
  - `unsigned_condition`
  - `signed_condition`
  - `comparison_dominates_p`
- CFG-changing helpers:
  - `delete_related_insns`
  - `delete_for_peephole`
  - `redirect_jump_1`
  - `redirect_jump`
  - `redirect_jump_2`
  - `invert_jump_1`
  - `invert_jump`
- Structural equality helper: `rtx_renumbered_equal_p`.

## Control Flow
- `rebuild_jump_labels_*` is the core metadata rebuild flow: reset label usage state with `init_label_info`, then rescan RTL with `mark_all_labels`, and optionally account for `forced_labels`.
- `mark_all_labels` has two traversal modes:
  - CFG-layout mode walks by basic block and also scans jump-table data in block headers/footers.
  - Linear-chain mode walks the instruction stream, tracking a previous non-jump insn to opportunistically propagate label references into `JUMP_LABEL`.
- `mark_jump_label_1` recursively descends RTL expressions, increments `LABEL_NUSES`, updates `JUMP_LABEL`, and adds `REG_LABEL_TARGET` or `REG_LABEL_OPERAND` notes depending on whether a label is a primary target or a non-target operand use.
- `cleanup_barriers` repairs stale instruction-stream layout assumptions by deduplicating barriers and moving them adjacent to the true preceding control-transfer instruction.
- Branch-redirection flow is two-phase:
  - `redirect_jump_1` or `invert_jump_1` accumulates validated RTL edits;
  - `apply_change_group` commits them;
  - `redirect_jump_2` fixes label counts, notes, crossing-jump state, and optional deletion of now-unused targets.
- `delete_related_insns` recursively removes labels, barriers, jump tables, and now-unreachable successor code based on `LABEL_NUSES` and structural position after barriers.

## Dependencies
- Deeply coupled to GCC RTL internals through headers such as `rtl.h`, `cfgrtl.h`, `emit-rtl.h`, `recog.h`, `rtl-iter.h`, `backend.h`, and `target.h`.
- Uses basic block and current-function state (`cfun`, `FOR_EACH_BB_FN`, `BLOCK_FOR_INSN`, `BB_END`).
- Depends on target-specific comparison reversal hooks such as `REVERSIBLE_CC_MODE` and `REVERSE_CONDITION`.
- Pass registration depends on the RTL pass framework via `tree-pass.h`.

## Integration Points
- Called by other RTL passes that need reliable `JUMP_LABEL` / `LABEL_NUSES` state before transforming control flow.
- The barrier cleanup pass plugs into GCC's pass manager as `make_pass_cleanup_barriers`.
- Comparison helpers are general utilities for canonicalizing or inverting branch predicates across the backend.
- Redirection and deletion helpers support branch threading, CFG cleanup, peepholes, and machine-dependent rewrites that preserve metadata consistency.

## Risks
- The file maintains several fragile invariants at once: instruction-chain links, CFG block boundaries, `JUMP_LABEL`, `LABEL_NUSES`, and register notes. A partial update can desynchronize later passes.
- Some interfaces are explicitly marked deprecated (`condjump_p`, `condjump_in_parallel_p`, `delete_related_insns` usage notes), indicating compatibility burden and potential behavioral traps.
- Floating-point comparison reversal is subtle; the code distinguishes safe IEEE-aware reversals from unsafe ones, and callers that pick the wrong helper can miscompile NaN-sensitive branches.
- Recursive deletion of unreachable insns and labels is powerful but can cascade through jump tables and barrier-separated regions.
- The file has to handle nontrivial RTL shapes such as `PARALLEL`, `UNSPEC`, `SEQUENCE`, asm operands, jump tables, and return-like patterns, making edge cases easy to miss.

## Test/Build Signals
- No local selftest block is visible in this file, so confidence comes primarily from broad backend build/test coverage rather than unit-style checks here.
- The presence of a concrete pass object and many exported utilities suggests this file is on a critical backend path: build failures or semantic regressions here would surface across many targets and optimization passes.

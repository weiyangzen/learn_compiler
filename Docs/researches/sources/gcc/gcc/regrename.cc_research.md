# Research: sources/gcc/gcc/regrename.cc

## Purpose
`regrename.cc` implements GCC's RTL register-renaming pass (`rnreg`). Its job is to post-process the allocator's hard-register assignment, build local and cross-basic-block def/use chains for hard registers, and opportunistically substitute a different hard register when the replacement is legal and likely to improve register-file usage. The pass runs after dataflow (`df`) analysis and before later RTL consumers that expect finalized register usage.

## Important APIs/data structures
- `du_head`: per-chain state. It tracks the current hard register number, width in hard registers, first/last `du_chain` node, tie relationships to move-linked chains, conflict bitmaps, call-clobber masks, ABI bits, and `cannot_rename` / `renamed` state.
- `du_chain`: one occurrence of a register within an instruction, holding the `rtx_insn *`, the `rtx *` location to rewrite, and the required `reg_class`.
- `operand_rr_info` and `insn_rr_info`: optional per-insn operand metadata populated when a caller asks `regrename_analyze` to preserve chain information for operands.
- Global pass state:
  - `id_to_chain`: vector mapping chain ids to canonical `du_head` objects.
  - `open_chains` plus `open_chains_set`: currently live tracked chains while scanning a block.
  - `live_in_chains` and `live_hard_regs`: partition of live hard registers between tracked chains and untracked live ranges.
  - `tick[]` / `this_tick`: round-robin freshness heuristic used to choose less-recently-used rename targets.
- Public entry points:
  - `regrename_init(bool)` and `regrename_finish()`
  - `regrename_analyze(bitmap, bool)`
  - `regrename_chain_from_id(unsigned)`
  - `find_rename_reg(...)`
  - `regrename_find_superclass(...)`
  - `regrename_do_replace(...)`
- Pass wiring:
  - `regrename_optimize()`
  - `pass_regrename::gate()` and `pass_regrename::execute()`
  - `make_pass_regrename(...)`

## Control flow
- Pass entry is `regrename_optimize()`. It enables the needed DF flags, registers the note problem, runs `df_analyze()`, initializes renamer storage, analyzes chains, renames them, then frees temporary state.
- `regrename_analyze()` is the analysis driver.
  - It computes inverse postorder over the CFG.
  - It allocates one `bb_rename_info` per basic block and attaches it to `bb->aux` when the block is eligible.
  - For each block, `init_rename_info()` seeds incoming live hard registers and may pre-open chains based on predecessor observations.
  - `build_def_use()` performs the main RTL scan, instruction by instruction.
  - After block-local scanning, `regrename_analyze()` records open chains for successors, then performs two CFG stitching passes:
    - incoming-edge verification marks chains unrenamable if all live predecessors do not expose a compatible outgoing chain;
    - outgoing-edge processing merges matching chains across edges via `merge_chains()`.
- `build_def_use()` is the core per-block state machine.
  - It recognizes operands with `extract_constrain_insn()` / `preprocess_constraints()`.
  - It optionally allocates `insn_rr` operand records.
  - It handles each non-debug insn in staged order: early clobbers, reads outside operands, operand reads, `REG_DEAD`, call-crossing metadata, write termination, hard-register stores/clobbers outside operands, new output chains, `REG_UNUSED`, and CFA restore/register notes.
  - It aborts the whole block if overlapping or size-mismatched tracking makes liveness ambiguous (`fail_current_block`).
  - It scans debug bind instructions separately, treating them as `ALL_REGS` reads.
- `scan_rtx()`, `scan_rtx_address()`, and `scan_rtx_reg()` recursively walk RTL and update chain state.
  - `scan_rtx_reg()` creates chains, appends uses, terminates chains, ties move-related chains, and marks impossible overlaps or class mismatches as `cannot_rename`.
  - Address handling distinguishes base and index roles and uses target-specific base/index admissibility.
- `rename_chains()` iterates over every canonical chain after analysis.
  - It skips chains that are fixed, global, frame-pointer-sensitive, too short, or already proven unsafe.
  - `regrename_find_superclass()` accumulates the superunion of operand register classes and marks unavailable classes.
  - `find_rename_reg()` merges lifetime conflicts, consults `targetm.preferred_rename_class`, honors tied chains, avoids noop-move regressions, and searches candidate hard registers with a two-pass preferred-class/other-class policy.
  - `regrename_do_replace()` uses `validate_change()` plus `apply_change_group()` to rewrite all recorded RTL locations as one atomic transformation.

## Dependencies
- RTL and machine description infrastructure: `rtl.h`, `recog.h`, `emit-rtl.h`, `addresses.h`, `insn-config.h`, `tm_p.h`.
- Dataflow and CFG analysis: `df.h`, `cfganal.h`.
- Register metadata and hard-register helpers from `regs.h`.
- Target hooks and ABI information: `target.h`, `function-abi.h`, `targetm.preferred_rename_class`, `targetm.hard_regno_mode_ok`, `call_clobbered_in_region_p`.
- Pass manager infrastructure from `tree-pass.h`.
- The implementation relies on many target-global tables such as `fixed_regs`, `global_regs`, `reg_class_contents`, `reg_class_superunion`, `reg_names`, and frame-pointer configuration macros.

## Integration points
- Registered as the `rnreg` RTL pass through `make_pass_regrename()`, guarded by `optimize > 0 && flag_rename_registers`.
- Consumes DF live-in/live-out sets and per-insn def/use information, so its correctness depends on fresh `df_analyze()` state.
- Updates RTL through `validate_change()` and marks chosen hard registers live with `df_set_regs_ever_live()`, influencing prologue/epilogue and caller-save decisions downstream.
- Exposes reusable analysis utilities through the header so other code can request operand-level chain information or manually query rename candidates.
- Respects scheduler-sensitive blocks by default: `regrename_analyze(NULL, false)` skips blocks with `BB_DISABLE_SCHEDULE`.

## Risks
- The analysis is intentionally conservative around overlaps, mixed-width accesses, partial writes, autoincrement corner cases, asm operands that originally referenced hard registers, and call destinations. These cases can disable renaming or abort a whole block.
- Cross-block stitching depends on exact hard-register number and width matches on all relevant CFG edges. Any mismatch makes the chain unrenamable.
- Replacement validity is deferred to `validate_change()` / `apply_change_group()`. Chains that look legal structurally can still fail because of machine-description predicates such as `match_parallel`.
- The pass is tightly coupled to hard-register semantics and target hooks; target bugs in register classes, rename legality, or ABI clobber masks can surface here as silent missed optimizations or miscompiles.
- Debug insns are treated specially to avoid `-fcompare-debug` regressions, which means debug-only references widen classes and complicate chain contents.

## Test/build signals
- This file defines a normal GCC RTL pass object with `TODO_df_finish`, indicating it expects the standard DF cleanup after execution.
- Successful build integration requires the pass to compile against GCC's RTL, DF, and target interfaces; breakage would likely appear as signature mismatches in target hooks, DF APIs, or pass-manager registration.
- Runtime validation signal is built into `regrename_do_replace()`: failed transformations are rejected rather than forced.
- Dump support is extensive through `dump_file`, giving chain creation, closure, merge, and rename decisions. GCC tests that compare RTL dumps or validate `-frename-registers` behavior are the practical regression signal for this pass.

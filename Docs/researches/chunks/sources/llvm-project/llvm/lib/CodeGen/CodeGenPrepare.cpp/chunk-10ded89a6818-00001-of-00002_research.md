## `sources/llvm-project/llvm/lib/CodeGen/CodeGenPrepare.cpp`

This chunk implements the front half of LLVM’s `CodeGenPrepare` function pass, which rewrites LLVM IR into forms that are easier or cheaper for SelectionDAG-based code generation. The visible code covers pass setup, main iteration, block cleanup, branch/compare prep, call/intrinsic prep, GC relocate simplification, address-mode sinking, type-promotion transactions, and several target-driven late IR rewrites.

Important symbols and configuration:

- `CodeGenPrepare`: main worker class holding target analyses (`TargetMachine`, `TargetLowering`, `TargetRegisterInfo`, `TargetTransformInfo`, `TargetLibraryInfo`), CFG/profile analyses (`DominatorTree`, `LoopInfo`, `BFI`, `BPI`, `PSI`), and per-function state such as `SunkAddrs`, `InsertedInsts`, `PromotedInsts`, `RemovedInsts`, `LargeOffsetGEPMap`, and `FreshBBs`.
- `CodeGenPrepareLegacyPass` and `CodeGenPreparePass::run`: legacy and new pass-manager entry points. Both initialize the same worker state and call `CodeGenPrepare::_run`.
- Hidden `cl::opt` flags control many transformations, including branch opts, GC opts, select-to-branch, address sinking behavior, extension/load promotion, large GEP offset splitting, PHI type optimization, and huge-function throttling.
- `ModifyDT`: tracks whether a transform changed only local instruction order or the CFG/dominator tree.
- `ExtAddrMode`: LLVM IR-level extension of `TargetLowering::AddrMode`, retaining actual `Value *` fields for base/scaled registers and inbounds state.
- `TypePromotionTransaction`: rollback-capable IR mutation system used while speculatively pushing sign/zero extensions through address expressions.
- `AddressingModeMatcher` and `AddressingModeCombiner`: target-aware machinery for matching, combining, and sinking address computations into memory users.
- `PhiNodeSet` and `SimplificationTracker`: deterministic helper structures for creating/matching PHIs/selects during address-mode combining.

Main flow visible in `_run`:

- Sets section prefixes (`hot`, `unlikely`, `unknown`) using basic-block-sections profile and profile-summary information.
- Optionally performs slow-division bypassing.
- Removes `llvm.assume` before block cleanup.
- Eliminates mostly-empty PHI-only branch blocks, then optionally splits branch conditions and indirect-branch critical edges.
- Iterates over blocks calling `optimizeBlock` until no more changes. For huge functions, uses `FreshBBs` to avoid repeatedly scanning every block.
- Performs deferred cleanup/combining after each iteration: `mergeSExts`, `splitLargeGEPOffsets`, `optimizePhiTypes`, `eliminateFallThrough`, and deletion of removed promoted instructions.
- After the main loop, folds terminators, deletes dead blocks, simplifies GC relocates, and repairs debug/pseudo-probe placement.

Important implemented transformations in this chunk:

- Block cleanup:
  - `eliminateAssumptions`
  - `eliminateFallThrough`
  - `eliminateMostlyEmptyBlocks`
  - `eliminateMostlyEmptyBlock`
  - profitability checks to avoid removing useful loop preheaders or switch/indirect-branch copy-placement blocks.
- GC:
  - `simplifyOffsetableRelocate` replaces derived `gc.relocate` calls with GEPs from a relocated base when offsets are small constant GEP indices and placement is safe.
- Cast/compare sinking:
  - `SinkCast` and `OptimizeNoopCopyExpression`
  - `sinkCmpExpression`
  - `foldICmpWithDominatingICmp`
  - `swapICmpOperandsToExposeCSEOpportunities`
  - `foldFCmpToFPClassTest`
- Arithmetic compare folding:
  - unsigned add/sub overflow compares can be rewritten to `llvm.uadd.with.overflow` / `llvm.usub.with.overflow`.
  - `unfoldPowerOf2Test` decanonicalizes `ctpop`-based power-of-two tests when target `ctpop` is not cheap.
  - `optimizeURem` can replace `urem` of a loop increment with a secondary remainder induction value under strict loop/NUW/invariance conditions.
- Calls/intrinsics:
  - pointer argument alignment improvements via target lowering hooks.
  - memcpy/memmove/memset alignment refinement.
  - cold-call address sinking.
  - deletion or folding of runtime-check/widenable-condition intrinsics.
  - AArch64 `stxr`/`stlxr` zext sinking.
  - invariant-group intrinsic stripping.
  - `cttz`/`ctlz` despeculation when zero input is defined and counting zeros is expensive.
  - masked gather/scatter/load/store address canonicalization.
  - mul-with-overflow splitting into fast no-overflow and fallback overflow paths.
- Tail calls:
  - `dupRetToEnableTailCallOpts` duplicates return instructions into predecessor blocks when doing so enables likely tail calls, handling PHIs, bitcasts, extractvalue, pseudo probes, lifetime ends, and `fake_use`.

Dependencies and integration role:

- Heavily depends on LLVM IR, analysis, transform-utils, CodeGen target interfaces, and SelectionDAG concepts.
- Target-specific profitability and legality come mostly from `TargetLowering`, `TargetRegisterInfo`, `TargetTransformInfo`, and `TargetMachine`.
- CFG updates are coordinated through `DomTreeUpdater`; `LoopInfo`, `BFI`, and `BPI` are updated or rebuilt in selected paths.
- This pass sits late enough to make target-informed IR changes, but before instruction selection, so it intentionally shapes IR for SelectionDAG’s block-local matching limitations.

Risks and sharp edges visible here:

- Many transforms are heuristic and target-dependent; profitability mistakes can increase register pressure or code size.
- CFG rewrites must keep `DominatorTree`, `LoopInfo`, `BFI`, and PHIs consistent. The code includes explicit update paths and debug verification hooks.
- Address sinking is complex around PHIs/selects, non-integral pointers, address spaces, TLS globals, and pointer/int casts.
- Type promotion is speculative and relies on precise rollback; missed rollback state could corrupt IR.
- Huge-function handling intentionally trades optimization coverage for compile-time control.
- Several comments note incomplete or conservative behavior, especially around GC relocate dominance, GEP splitting, gather/scatter forms, and overflow optimization refinements.

Study notes:

- Start with `_run` to understand pass sequencing and why some cleanups happen before/after the main optimization loop.
- Then study `optimizeCallInst`, `optimizeCmp`, and `optimizeMemoryInst`; these are major dispatch points for target-aware rewrites.
- `AddressingModeMatcher` is central to CodeGenPrepare’s purpose: it reconstructs legal target address modes from IR and decides whether to sink or duplicate computations.
- `TypePromotionTransaction` is worth reading as infrastructure before studying extension-load promotion, because much of the promotion logic assumes rollback semantics.
- The file is intentionally conservative in many places because it runs very late, where IR changes directly affect register pressure, tail calls, debug info, and SelectionDAG pattern visibility.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/JumpThreading.cpp`
Purpose: main implementation of LLVM’s Jump Threading scalar pass. It folds branches/switches/indirect branches when predecessor-specific facts make destinations known, duplicates small blocks when profitable, and updates CFG/profile/SSA state incrementally.

Important symbols/configuration:
- `JumpThreadingPass::run` / `runImpl`: pass entrypoints for new PM and shared implementation; reject targets with branch divergence.
- Tuning flags: `jump-threading-threshold`, `jump-threading-implication-search-threshold`, `jump-threading-phi-threshold`, `jump-threading-across-loop-headers`.
- Stats: `NumThreads`, `NumFolds`, `NumDupes`.
- Core transforms: `processBlock`, `processThreadableEdges`, `tryThreadEdge`, `threadEdge`, `duplicateCondBranchOnPHIIntoPred`, `maybethreadThroughTwoBasicBlocks`, `threadThroughTwoBasicBlocks`.
- Fact inference helpers: `computeValueKnownInPredecessorsImpl`, `evaluateOnPredecessorEdge`, `replaceFoldableUses`, `getJumpThreadDuplicationCost`.
- Maintenance helpers: `updateSSA`, `cloneInstructions`, `splitBlockPreds`, `updateBlockFreqAndEdgeWeight`, `runExternalAnalysis`, `getOrCreateBPI/BFI`.

Dependencies:
- Heavy use of `LazyValueInfo`, `DominatorTree`/`DomTreeUpdater`, `AliasAnalysis`, `TargetLibraryInfo`, `TargetTransformInfo`.
- Optional profile maintenance via `BlockFrequencyInfo`, `BranchProbabilityInfo`, and branch weight metadata.
- CFG/IR utilities from `BasicBlockUtils`, `Local`, `Cloning`, `SSAUpdater`, `ValueMapper`.
- Guard/assume-aware reasoning via `GuardUtils`; debug info maintenance via `DbgVariableRecord`, atom remapping, redundant dbg cleanup.

Integration role:
- Sits in scalar CFG simplification space, but is profile- and analysis-aware.
- Preserves `LazyValueAnalysis` and `DominatorTreeAnalysis`; explicitly does not claim BPI/BFI preservation yet, though it tries to keep cached instances updated.
- Interleaves canonicalization with enabling transforms: unfolds selects, merges empty blocks, performs load PRE-like simplification, propagates guard conditions, and updates LVI when edges/blocks change.

Risks:
- Correctness relies on careful incremental maintenance of DT/LVI/BPI/BFI and on avoiding unsafe RAUW around guards/assumes; `replaceFoldableUses` exists specifically to avoid mis-replacing earlier uses.
- Loop-header avoidance is heuristic (`findLoopHeaders` via backedges) and comments note limitations if `LoopHeaders` is not populated or perfectly maintained.
- Profitability is threshold-based; duplication cost model is intentionally approximate and may trade compile time/code size against simplification opportunity.
- Several paths special-case unreachable/dead CFG and poison/undef/freeze semantics; these are subtle and easy regression points.

Study notes:
- Read `processBlock` first: it is the dispatch hub and shows pass order.
- Then trace one threading path: `computeValueKnownInPredecessorsImpl` -> `processThreadableEdges` -> `tryThreadEdge` -> `threadEdge` -> `updateSSA`.
- Separate “fold” cases from “duplicate/clone” cases; LLVM uses both depending on whether all predecessors agree or only some do.
- Profile metadata handling is not incidental here; `updatePredecessorProfileMetadata` and `updateBlockFreqAndEdgeWeight` show how CFG simplifications feed branch heuristics.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LICM.cpp`
Purpose: implementation of Loop Invariant Code Motion for both legacy and new pass managers, plus loop-nest mode. It hoists loop-invariant instructions to preheaders, sinks loop-only-used values to exits, and promotes loop-local memory to scalars when safe.

Important symbols/configuration:
- Pass wrappers: `LegacyLICMPass`, `LICMPass`, `LNICMPass`.
- Main engine: `LoopInvariantCodeMotion::runOnLoop`.
- Tuning flags: `disable-licm-promotion`, `licm-control-flow-hoisting`, `licm-force-thread-model-single`, `licm-max-num-uses-traversed`, reassociation limits, `licm-mssa-optimization-cap`, `licm-mssa-max-acc-promotion`.
- Stats track sinking/hoisting/promotion/reassociation/block cloning.
- Core movement routines: `sinkRegion`, `hoistRegion`, `sink`, `hoist`, `moveInstructionBefore`, `eraseInstruction`.
- Legality/profitability gates: `canSinkOrHoistInst`, `canHoistLoad`, `isSafeToExecuteUnconditionally`, `noConflictingReadWrites`, `pointerInvalidatedByLoop`.
- Promotion path: `collectPromotionCandidates`, `promoteLoopAccessesToScalars`, `LoopPromoter`.
- Arithmetic/GEP canonicalization helpers: `hoistMinMax`, `hoistGEP`, `hoistAdd/Sub`, `hoistMulAddAssociation`, `hoistBOAssociation`, `hoistSubAddAssociation`.
- `ControlFlowHoister`: optional CFG duplication framework to hoist conditional branches/PHIs.

Dependencies:
- Requires `MemorySSA`; pass errors out without it in new PM.
- Uses `LoopInfo`, `DominatorTree`, `ScalarEvolution`, `AssumptionCache`, `TargetLibraryInfo`, `TargetTransformInfo`, `OptimizationRemarkEmitter`, alias analysis.
- Promotion uses `SSAUpdater`, `AliasSetTracker`, `PredIteratorCache`, `LoadAndStorePromoter`.
- Safety depends on `ICFLoopSafetyInfo` / `LoopSafetyInfo`, funclet coloring, coroutine checks, and unwind visibility helpers.

Integration role:
- Canonical middle-end loop pass that both simplifies loops for later optimization and exposes scalar opportunities by moving memory/control flow.
- Expects loops in LCSSA and preserves/revalidates LCSSA after transformations; may call `formLCSSARecursively`.
- Updates MemorySSA incrementally through `MemorySSAUpdater`, and preserves MemorySSA in pass results.
- Supports both regular LICM and loop-nest LICM; loop-nest mode changes sinking behavior and some use checks.

Risks:
- Safety logic is dense: speculation, aliasing, unwind visibility, thread-local assumptions, funclets, atomics, coroutine suspend blocks, invariant metadata, and MemorySSA caps all affect legality.
- Promotion is especially subtle: it distinguishes hoistability of loads from safety of inserting stores on exits; incorrect reasoning here would violate memory model or faulting behavior.
- Control-flow hoisting duplicates blocks and rewires dominators/preheaders; correctness depends on tight DT/LI/MSSA maintenance.
- Some compile-time/precision tradeoffs are explicit (`SetLicmMssaOptCap`, promotion access cap), so behavior can intentionally become conservative or imprecise.

Study notes:
- Start with `runOnLoop` to see overall phase order: sink -> hoist -> promote -> LCSSA repair.
- For legality, read `canSinkOrHoistInst` together with `canHoistLoad`, `pointerInvalidatedByLoop`, and `isSafeToExecuteUnconditionally`.
- For scalar promotion, trace `collectPromotionCandidates` into `promoteLoopAccessesToScalars`; it captures most of LICM’s memory reasoning.
- Arithmetic reassociation is a second, more local subsystem layered on top of basic LICM; treat it separately from the core motion logic.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopAccessAnalysisPrinter.cpp`
Purpose: tiny printer pass that materializes `LoopAccessAnalysis` results for every loop in a function and prints them to a stream.

Important symbols/configuration:
- `LoopAccessInfoPrinterPass::run(Function &, FunctionAnalysisManager &)`.
- Uses `AllowPartial` when calling `LAIs.getInfo(*L, AllowPartial).print(...)`.
- Iterates loops with `SmallPriorityWorklist<Loop *, 4>` plus `appendLoopsToWorklist`.

Dependencies:
- Reads `LoopAccessAnalysis` and `LoopAnalysis` from the function analysis manager.
- Depends on loop traversal utility in `Transforms/Utils/LoopUtils.h`.

Integration role:
- Pure analysis consumer/debugging aid; returns `PreservedAnalyses::all()`.
- Prints per-function header, then per-loop header block name and indented analysis dump.

Risks:
- Minimal implementation risk; main behavioral knob is `AllowPartial`, which affects how incomplete access-analysis info is reported.
- Output ordering depends on the priority worklist traversal supplied by `appendLoopsToWorklist`.

Study notes:
- Useful as the observable/debug surface for `LoopAccessAnalysis`; this file is mostly orchestration, not analysis logic.
- The key integration point is `LAIs.getInfo(*L, AllowPartial).print(OS, 4)`, so understanding the printed content requires reading the analysis implementation elsewhere.

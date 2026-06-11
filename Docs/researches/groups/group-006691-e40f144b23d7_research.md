## `sources/llvm-project/llvm/lib/Transforms/Utils/Local.cpp`

- Purpose: large grab-bag of local IR/CFG rewrite helpers used across LLVM transforms. Visible clusters are terminator folding, dead-instruction deletion, empty-block/PHI cleanup, debug-info preservation/salvage, metadata merging/copying, invoke/call conversion, unreachable-block cleanup, alignment enforcement, dominated-use rewriting, and idiom recognition for `bswap`/`bitreverse`.
- Important symbols/config:
  - Stats/options: `NumRemoved`, `NumPHICSEs`, `PHICSEDebugHash`, `PHICSENumPHISmallSize`, `MaxPhiEntriesIncreaseAfterRemovingEmptyBlock`, `BitPartRecursionMaxDepth`.
  - CFG simplifiers: `ConstantFoldTerminator`, `MergeBasicBlockIntoOnlyPred`, `TryToSimplifyUncondBranchFromEmptyBlock`, `removeUnreachableBlocks`, `changeToUnreachable`, `removeUnwindEdge`, `changeToCall`, `changeToInvokeAndSplitBasicBlock`.
  - DCE helpers: `isInstructionTriviallyDead`, `wouldInstructionBeTriviallyDead`, `RecursivelyDeleteTriviallyDeadInstructions`, `RecursivelyDeleteDeadPHINode`, `SimplifyInstructionsInBlock`.
  - PHI handling: `EliminateDuplicatePHINodes*`, PHI redirection helpers, thresholded PHI-entry growth guard.
  - Debug handling: `LowerDbgDeclare`, `ConvertDebugDeclareToDebugValue` overloads, `insertDebugValuesForPHIs`, `replaceDbgDeclare`, `replaceDbgValueForAlloca`, `salvageDebugInfo*`, `replaceAllDbgUsesWith`, `dropDebugUsers`, `remapDebugVariable`.
  - Metadata/alignment: `combineMetadata`, `copyMetadataForLoad`, `copyNonnullMetadata`, `copyRangeMetadata`, `tryEnforceAlignment`, `getOrEnforceKnownAlignment`, `patchReplacementInstruction`.
  - Misc IR utilities: `recognizeBSwapOrBitReverseIdiom`, `callsGCLeafFunction`, `canReplaceOperandWithVariable`, `invertCondition`, `inferAttributesFromOthers`, `OverflowTracking`.
- Dependencies/integration:
  - Heavily tied to LLVM IR plus analyses: `TargetLibraryInfo`, `DominatorTree`/`DomTreeUpdater`, `MemorySSAUpdater`, `ScalarEvolution`-adjacent value reasoning via `ValueTracking` and `InstructionSimplify`, debug metadata APIs, branch/profile metadata, operand bundles, and `PatternMatch`.
  - Integration style is “utility backbone”: callers can request structural rewrites while optionally keeping domtree and MemorySSA coherent.
- Risks:
  - Many helpers require optional analysis updaters; calling without matching updater behavior can leave analyses stale.
  - CFG rewrites must preserve PHIs, loop metadata, block-address semantics, and profile weights; code contains many targeted special cases because this is easy to get wrong.
  - Debug salvage is intentionally conservative; unsupported patterns degrade to kill/poisoned locations.
  - Metadata merging is policy-heavy and subtle; incorrect reuse can overstate aliasing, ranges, nonnull/noundef, or profiling facts.
  - `recognizeBSwapOrBitReverseIdiom` relies on bounded recursive provenance analysis and only supports relatively constrained bit patterns/types.
- Study notes:
  - Read in slices, not top-to-bottom: `ConstantFoldTerminator` -> DCE helpers -> empty-block/PHI merging -> debug pipeline -> metadata helpers.
  - Several routines encode invariants not obvious from signatures, especially “loop metadata on latch branches”, “undef/poison PHI equivalence”, and “debug users may need salvage/move to avoid use-before-def”.
  - Good anchor functions for cross-repo references are `ConstantFoldTerminator`, `RecursivelyDeleteTriviallyDeadInstructions`, `LowerDbgDeclare`, and `combineMetadataForCSE`.

## `sources/llvm-project/llvm/lib/Transforms/Utils/LoopConstrainer.cpp`

- Purpose: rewrites a canonical loop into up to three loops (`preloop`, constrained `main`, `postloop`) so the main loop runs only over a safe subrange of the original iteration space, primarily to avoid IV-overflow hazards while preserving semantics.
- Important symbols/config:
  - `ClonedLoopTag` metadata marks cloned latch terminators to avoid recloning.
  - Safety predicates: `isLoopEntryGuardedByCond`, `isSafeIncreasingBound`, `isSafeDecreasingBound`, `getNarrowestLatchMaxTakenCountEstimate`.
  - `LoopStructure::parseLoopStructure` is the gatekeeper: requires LoopSimplify form, single latch, conditional latch branch with integral `icmp`, affine `SCEVAddRec` induction, computable latch max count, and safe normalized predicates/bounds.
  - `DisableAllLoopOptsOnLoop` stamps loop metadata to disable unroll/vectorize/LICM-versioning/distribution on cloned slow-path loops.
  - `LoopConstrainer` methods:
    - `cloneLoop` clones blocks and LCSSA exit PHI inputs.
    - `changeIterationSpaceEnd` rewires preheader/latch/exit control flow, inserts `.exit.selector` and `.pseudo.exit`, and synthesizes PHIs carrying latest header values plus `indvar.end`.
    - `rewriteIncomingValuesForPHIs`, `createPreheader`, `createClonedLoopStructure`, `run`.
- Dependencies/integration:
  - Depends on `LoopInfo`, `ScalarEvolution`, `SCEVExpander`, `DominatorTree`, loop-cloning utilities, LCSSA formation, and `simplifyLoop`.
  - Integration role is a restructuring pass utility: it clones loops, recalculates DT, rebuilds loop tree entries, then canonicalizes all produced loops.
- Risks:
  - Legality is tightly coupled to SCEV reasoning. Unsupported predicates, unavailable loop-entry invariants, non-affine IVs, missing nowrap facts, or unsafe bound arithmetic reject transformation.
  - `run()` fully recalculates dominators after CFG surgery, implying the transformation is invasive and not cheaply incremental.
  - Only signed-main-loop `nsw` strengthening is added at the end; unsigned strengthening is explicitly not implemented.
  - Cloned pre/post loops are intentionally optimization-disabled; this preserves correctness/profitability assumptions but can hide follow-on opportunities.
- Study notes:
  - `parseLoopStructure` is the semantic model: it normalizes “next-value latch compare” loops into `(start, step, exit-at, signedness, direction)`.
  - `changeIterationSpaceEnd` is the core CFG template to understand; it converts one loop into a subloop with guarded entry and a selector deciding between continuation and real exit.
  - The file assumes LoopSimplify + LCSSA discipline and repairs both after cloning; that is central to how exit PHIs are handled.

## `sources/llvm-project/llvm/lib/Transforms/Utils/LoopPeel.cpp`

- Purpose: computes profitable peel counts and performs loop peeling by cloning iterations either from the front or, in a constrained case, the last iteration.
- Important symbols/config:
  - Stats/options: `NumPeeled`, `NumPeeledEnd`, `UnrollPeelCount`, `UnrollAllowPeeling`, `UnrollAllowLoopNestsPeeling`, `UnrollPeelMaxCount`, `UnrollForcePeelCount`, `DisableAdvancedPeeling`, `EnablePeelingForIV`, `PeeledCountMetaData`.
  - Legality/profitability entry points: `canPeel`, `canPeelLastIteration`, `computePeelCount`, `gatherPeelingPreferences`.
  - Heuristics:
    - `PhiAnalyzer` estimates iterations needed for header PHIs to become loop-invariant or induction-like after peeling.
    - `peelToTurnInvariantLoadsDereferenceable` looks for invariant loads that become safe/dereferenceable after peeling the first iteration.
    - `countToEliminateCompares` and `shouldPeelLastIteration` use SCEV to eliminate compare/select/minmax conditions by making early or final iterations constant-foldable.
    - `violatesLegacyMultiExitLoopCheck` preserves historical profile-based peeling conservatism.
  - Transformation core: `cloneLoopBlocks` and `peelLoop`.
- Dependencies/integration:
  - Uses `LoopInfo`, `LoopBlocksDFS`, `ScalarEvolution` and SCEV pattern matching, `TargetTransformInfo`, `AssumptionCache`, `DominatorTree`, cloning/remapping utilities, LoopSimplify, and loop/profile metadata helpers.
  - Integrates with noalias metadata cloning (`identifyNoAliasScopesToClone`, `cloneAndAdaptNoAliasScopes`) and loop estimated trip count metadata maintenance.
- Risks:
  - Profitability is heuristic-heavy and gated by code-size threshold, prior peeled count, target prefs, profile/trip-count availability, and special cases like unreachable/deopt exits.
  - `peelLoop` mutates CFG, LoopInfo, DT, SE, LCSSA, loop metadata, and branch/trip-count metadata; incorrect sequencing would corrupt multiple analyses.
  - Last-iteration peeling is deliberately narrow: single peeled iteration only, latch exit only, specific step-1 equality form.
  - Advanced peeling can be disabled for convergent-target concerns; `canPeel` changes behavior substantially under `DisableAdvancedPeeling`.
- Study notes:
  - Read `computePeelCount` before `peelLoop`; most policy lives there.
  - `PhiAnalyzer` is local and intentionally lightweight compared with full SCEV IV analysis; it is useful for understanding “peel to simplify PHIs” rather than generic induction discovery.
  - `cloneLoopBlocks` shows the implementation pattern LLVM uses for peeled iterations: clone RPO blocks, remap, resolve header PHIs statically per peeled iteration, patch exit PHIs/LCSSA, and then simplify the resulting loop again.

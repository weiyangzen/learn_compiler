## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp`
Purpose: implements the `loop-load-elim` scalar pass, replacing loop-carried loads with forwarded values from prior-iteration stores when LoopAccessAnalysis can prove a distance-1 dependence, optionally via loop versioning plus runtime memchecks.

Important symbols/configuration:
- `CheckPerElim` and `LoadElimSCEVCheckThreshold` cap runtime alias checks and PSE predicate complexity.
- `StoreToLoadForwardingCandidate` models a `(StoreInst, LoadInst)` pair and validates “distance of one” with `PredicatedScalarEvolution`, `getPtrStride`, and `SCEVAddRecExpr`.
- `LoadEliminationForLoop::processLoop()` is the main pipeline: discover dependences, reject ambiguous/multi-store cases, collect memchecks, version loop if needed, then rewrite loads into a preheader load + loop-header `phi`.
- `NumLoopLoadEliminted` tracks successful eliminations.

Dependencies:
- Heavy use of `LoopAccessInfo` / `MemoryDepChecker` / runtime pointer checking from LAA.
- Requires `LoopInfo`, `DominatorTree`, `ScalarEvolution`, `PredicatedScalarEvolution`, `BlockFrequencyInfo`, `ProfileSummaryInfo`, `LoopVersioning`, and `SCEVExpander`.
- Uses `simplifyLoop` up front to canonicalize loops before analysis.

Integration role:
- Runs as a function pass over innermost rotated loops with exiting blocks.
- Preserves only dominator tree and loop analysis on change; clears cached `LoopAccessInfoManager` state after mutation.
- Fits after loop canonicalization and relies on SCEV/LAA precision to expose redundant backedge loads.

Risks:
- Deliberately limited to unit strides (`abs(stride) == 1`), unconditional header loads, single-source forwarding, and loops in simplify form.
- Versioning is refused for convergent ops and size-optimized code.
- Candidate pointers may cease to be `SCEVAddRecExpr` after versioning and must be revalidated.
- The preheader “initial load” changes execution placement, so conditional loads are excluded to avoid making memory accesses unconditional.

Study notes:
- The transform pattern is: preheader initial load, loop-header `phi`, replace uses of the original loop load, then original load becomes dead.
- `removeDependencesFromMultipleStores()` is an important conservatism point: same-block later store wins only in the trivial, ordered case.
- Runtime alias checks are targeted only at stores on the forwarding path versus candidate load pointers, not all loop accesses.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopPassManager.cpp`
Purpose: provides the loop pass manager implementation, including mixed scheduling of ordinary loop passes and loop-nest passes, plus the function-to-loop adaptor that canonicalizes functions and drives loop worklists.

Important symbols/configuration:
- Specialized `PassManager<Loop,...>::run()` dispatches to `runWithLoopNestPasses` or `runWithoutLoopNestPasses`.
- `runWithLoopNestPasses()` maintains a cached `LoopNest` object, rebuilds it when invalidated or when `LPMUpdater` reports structural change, and interleaves loop and loop-nest passes according to `IsLoopNestPass`.
- `FunctionToLoopPassAdaptor::run()` runs a small canonicalization FPM first, builds `LoopStandardAnalysisResults`, seeds the worklist, and iterates passes with `LPMUpdater`.
- `printPipeline()` methods serialize loop/loop-nest pass pipelines and adaptor syntax (`loop(...)` vs `loop-mssa(...)`).

Dependencies:
- Uses `LoopAnalysisManager`, `LoopAnalysisManagerFunctionProxy`, `PassInstrumentationAnalysis`, `MemorySSAAnalysis`, `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `TargetLibraryInfo`, and `TargetTransformInfo`.
- Relies on `LPMUpdater` to track deleted loops, sibling/child additions, and loop-nest invalidation.

Integration role:
- Core infrastructure for the new PM’s loop pipeline.
- Establishes contracts for loop passes: they may mutate the current loop, but invalidation is handled incrementally at loop granularity.
- Enforces optional MemorySSA discipline: if `UseMemorySSA` is enabled, any loop pass that fails to preserve it triggers `reportFatalUsageError`.

Risks:
- The comment in `PassManager<Loop,...>::run()` notes preserved-analysis handling is not fully correct for all parent/nested-loop invalidation cases.
- `LoopNest` validity currently piggybacks on `PreservedAnalyses` plus updater state; the file explicitly says this is an abuse and should move fully to `LPMUpdater`.
- In debug builds it assumes loops remain recursively in LCSSA form before each non-skipped pass.

Study notes:
- The adaptor uses postorder-like processing for ordinary loop mode and top-level-only processing for loop-nest mode.
- `Updater.setParentLoop(...)` after each pass is subtle but important: parent pointers can change during transforms, and stale values would break worklist mutation helpers.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopPredication.cpp`
Purpose: widens loop-variant guard/range checks into loop-invariant conditions so later passes such as unswitching can predicate the whole loop, and also supports widening certain deopt exits via widenable branches.

Important symbols/configuration:
- Feature flags: `EnableIVTruncation`, `EnableCountDownLoop`, `SkipProfitabilityChecks`, `LatchExitProbabilityScale`, `PredicateWidenableBranchGuards`, `InsertAssumesOfPredicatedGuardsConditions`.
- `LoopICmp` captures a parsed IV-vs-invariant comparison.
- `LoopPredication::parseLoopLatchICmp()` extracts supported latch forms; `widenICmpRangeCheck*()` builds widened conditions for incrementing and decrementing loops.
- `generateLoopLatchCheck()` and `isSafeToTruncateWideIVType()` enable type alignment between latch IVs and guard IVs by safe truncation.
- `predicateLoopExits()` is a second transform: folds analyzeable deopt exits into an external widenable branch and then makes those exits untaken.

Dependencies:
- Uses `ScalarEvolution` extensively for add recurrences, exit counts, truncation, and predicate reasoning.
- Depends on guard utilities (`parseWidenableGuard`, `isGuard`, `isGuardAsWidenableBranch`, `widenWidenableBranch`, `extractWidenableCondition`), `LoopInfo`, `DominatorTree`, `AliasAnalysis`, and optional `MemorySSAUpdater`.
- Inserts IR with `IRBuilder` and `SCEVExpander`, including `freeze` and optional `llvm.assume`.

Integration role:
- Runs as a loop pass and preserves standard loop analyses; preserves `MemorySSAAnalysis` when present.
- Targets canonical single-latch loops with affine IVs and supported predicates/steps.
- Bridges guards/deopt semantics with later scalar passes by making conditions loop-invariant and more hoistable.

Risks:
- The file explicitly avoids circular reasoning from SCEV no-wrap facts derived from the very guards being optimized.
- Legal coverage is intentionally narrow: forward loops with `ult/ule/slt/sle`, reverse loops with `ugt/uge/sgt/sge`, range checks in unsigned-less-than form, step `+1` or `-1` only.
- Profitability is heuristic and branch-weight-based; it may skip loops with other hotter exits.
- Widenable-branch handling must preserve guard shape, and inserted `freeze` is required to avoid UB on poison/undef when hoisting conditions.

Study notes:
- The long header comment is part of the implementation logic; it derives the widened predicates mathematically.
- `isLoopInvariantValue()` is broader than plain SCEV invariance and includes some invariant loads, specifically to break pass-ordering cycles with LICM/unswitching/peeling.
- `predicateLoopExits()` is separate from guard widening and is phrased around deopt profitability plus widenable semantics, not classic guard intrinsics.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopRotation.cpp`
Purpose: thin loop-pass wrapper around `LoopRotation(...)`, exposing policy knobs for header duplication, LTO-preparation mode, and optional exit-count checking.

Important symbols/configuration:
- CLI flags: `DefaultRotationThreshold`, `PrepareForLTOOption`, `EnableLoopHeaderDuplicationAtMinSize`.
- `LoopRotatePass` constructor carries `EnableHeaderDuplication`, `PrepareForLTO`, and `CheckExitCount`.
- `printPipeline()` prints these settings in angle-bracket form.
- `run()` computes a duplication threshold: default header-size threshold if duplication is allowed under size/vectorization policy, otherwise `0`.

Dependencies:
- Relies on `LoopRotationUtils.h`’s `LoopRotation(...)` helper plus `LoopInfo`, `TargetTransformInfo`, `AssumptionCache`, `DominatorTree`, `ScalarEvolution`, `MemorySSAUpdater`, and `SimplifyQuery`.
- Uses `hasVectorizeTransformation(&L) == TM_ForcedByUser` to keep rotation available for user-forced vectorization.

Integration role:
- Canonicalization pass in scalar loop pipelines; rotated loops are required or preferred by later passes such as vectorization and the load-elimination pass in this subset.
- Preserves the standard loop-pass analysis set and optionally MemorySSA.

Risks:
- At `minsize`, header duplication is normally disabled unless explicitly allowed or vectorization was forced by the user.
- Behavior can change under testing-only `rotation-prepare-for-lto`.
- The wrapper itself is simple, so most correctness/complexity lives in `LoopRotation(...)`, not visible here.

Study notes:
- This file is largely pass plumbing and policy.
- The threshold selection is the key visible decision: profitability/legal checks are delegated to the utility implementation.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopSimplifyCFG.cpp`
Purpose: loop-local CFG cleanup pass focused on simplifying noncanonical loop control flow to help other loop optimizations, mainly by constant-folding loop terminators and merging trivial blocks.

Important symbols/configuration:
- `EnableTermFolding` gates constant terminator folding.
- Statistics: `NumTerminatorsFolded`, `NumLoopBlocksDeleted`, `NumLoopExitsDeleted`.
- `getOnlyLiveSuccessor()` detects branches/switches with a single runtime-reachable successor.
- `ConstantTerminatorFoldingImpl` performs most analysis and mutation:
  - `analyze()` classifies live/dead loop blocks and exits, fold candidates, irreducible CFG, and whether the loop would be destroyed.
  - `handleDeadExits()` preserves static reachability of now-dead exits by splitting the preheader and inserting a dummy `switch`.
  - `foldTerminators()` replaces foldable terminators with unconditional branches.
  - `deleteDeadLoopBlocks()` updates `LoopInfo`, `DominatorTree`, and optional `MemorySSA`.
- `mergeBlocksIntoPredecessors()` does post-fold trivial block merging.

Dependencies:
- Uses `LoopInfo`, `LoopBlocksDFS`, `DominatorTree`, `DomTreeUpdater`, `ScalarEvolution`, `MemorySSAUpdater`, `BasicBlockUtils`, `LoopUtils`, and profile metadata helpers.
- Requires single-latch loops for the terminator-folding path.

Integration role:
- Runs as a loop pass and can notify `LPMUpdater` when the current loop is deleted.
- Acts as preparatory cleanup for later loop passes by removing constant control-flow noise and dead loop regions while preserving required loop-pass-manager invariants.

Risks:
- Explicitly refuses several cases: irreducible CFG, indirect loop entry without preheader, deletion of the current loop, and cases where blocks survive but stop belonging to the loop.
- Dead exits plus token values can break LCSSA; the pass bails if full token-aware LCSSA is not present.
- The dummy-switch technique preserves static reachability rather than immediate cleanliness; it is a temporary structural workaround.

Study notes:
- This file is unusually careful about `LoopInfo` invariants when removing nested dead loops and when the current loop’s relationship to outer loops changes.
- `handleDeadExits()` is the most distinctive mechanism here: it keeps exit blocks reachable from entry so later loop-pass-manager expectations remain satisfied even after deleting loop-to-exit edges.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopSink.cpp`
Purpose: performs the inverse of LICM for profiled code by sinking loop-invariant instructions from a loop preheader into colder blocks inside the loop when that reduces expected execution cost enough to justify duplication.

Important symbols/configuration:
- Statistics: `NumLoopSunk`, `NumLoopSunkCloned`.
- CLI knobs: `SinkFrequencyPercentThreshold` penalizes cloning-based sinking; `MaxNumberOfUseBBsForSinking` caps search cost.
- `adjustedSumFreq()` computes frequency with a cloning “tax” when multiple sink sites are needed.
- `findBBsToSinkInto()` searches cold loop blocks for a minimum-frequency dominating cover of all use blocks.
- `sinkInstruction()` handles placement, cloning, dominated-use rewrites, and MemorySSA updates.
- `sinkLoopInvariantInstructions()` scans preheader instructions in reverse order and uses LICM legality helpers (`canSinkOrHoistInst`) before sinking.

Dependencies:
- Uses `AAResults`, `LoopInfo`, `DominatorTree`, `BlockFrequencyInfo`, `MemorySSAUpdater`, `replaceDominatedUsesWith`, and LICM support (`SinkAndHoistLICMFlags`).
- Requires real profile data; the pass exits immediately without `F.hasProfileData()`.

Integration role:
- Function pass over loops in bottom-up order (`LI.getLoopsInPreorder()` then reverse pop).
- Complements LICM by moving preheader work back into cold paths when profiles say hoisting was not globally profitable.
- Preserves CFG analyses and MemorySSA on change.

Risks:
- Profile-driven only; static profiles are intentionally rejected as potentially suboptimal.
- Refuses instructions with loop-external uses, PHI uses from the preheader, too many use blocks, or sink targets lacking valid insertion points.
- Multi-target sinking grows code size; profitability is heuristic and driven by block frequency plus the percent-threshold tax.

Study notes:
- Sinking may either move the original instruction once or clone it into multiple blocks, then rewrite uses by block and domination.
- Reverse preheader traversal matters: later instructions must sink first so earlier dependencies can become sinkable afterward.
- Although it uses LICM legality checks, its optimization objective is frequency minimization, not just dominance or speculation safety.

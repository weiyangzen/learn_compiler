## `sources/llvm-project/llvm/lib/Analysis/Local.cpp`
- Purpose: implements `llvm::emitGEPOffset`, a helper that materializes the byte offset of a `getelementptr` as IR instead of keeping it implicit in pointer arithmetic.
- Important symbols: `emitGEPOffset(IRBuilderBase*, const DataLayout&, User *GEP, bool NoAssumptions)`; local `AddOffset` lambda accumulates scaled indices into one integer/vector offset. It preserves `nuw/nsw` when safe, but suppresses them if `NoAssumptions` is set.
- Dependencies: relies on `GEPOperator`, `gep_type_iterator`, `DataLayout`, `StructLayout`, `IRBuilder` integer/vector builders, and `TypeSize`. It handles scalar and vector index types.
- Integration role: shared low-level utility for analyses/transforms that need a canonical offset expression from a GEP, including struct-field offsets, element scaling, and vector splatting for vector GEP arithmetic.
- Risks: correctness depends on `DataLayout` and exact GEP typing; scalable/non-unit type sizes are represented via `CreateTypeSize`, so downstream passes must understand that form. Wrap flags are optimistic only when taken from the original GEP and can be suppressed.
- Study notes: follow the loop over GEP operands in lockstep with `gep_type_iterator`; the key cases are constant struct indices, scalar-to-vector splat, integer cast to the index type, and multiplication by sequential element stride.

## `sources/llvm-project/llvm/lib/Analysis/LoopAccessAnalysis.cpp`
- Purpose: core implementation of loop memory-dependence and runtime-disambiguation analysis used by vectorization and related loop transforms.
- Important configuration: many hidden `cl::opt`s steer behavior, including `force-vector-width`, `force-vector-interleave`, `runtime-memory-check-threshold`, `memory-check-merge-threshold`, `enable-mem-access-versioning`, `store-to-load-forwarding-conflict-detection`, `max-forked-scev-depth`, `laa-speculate-unit-stride`, and `hoist-runtime-checks`. `VectorizerParams` exposes the public knobs.
- Important symbols: `replaceSymbolicStrideSCEV`, `getStartAndEndForAccess`, `RuntimePointerChecking` and `RuntimeCheckingPtrGroup`, `AccessAnalysis`, `getPtrStride`, `getPointersDiff`, `MemoryDepChecker`, and `LoopAccessInfo`. These cover symbolic stride specialization, pointer bound derivation, runtime check construction, dependence classification, and top-level loop analysis.
- Dependencies: deeply tied to `ScalarEvolution`/`PredicatedScalarEvolution`, `AliasAnalysis`/`AliasSetTracker`, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `MemoryLocation`, `VectorUtils`, and IR metadata such as alias scopes and loop metadata. It also uses SCEV pattern matching heavily.
- Integration role: `LoopAccessInfo::analyzeLoop` scans loads/stores, rejects unsupported memory/convergent cases, collects symbolic strides, builds dependence sets, tries runtime pointer checks, optionally retries after unsafe dependence results, and emits optimization remarks. `LoopAccessInfoManager` caches per-loop results and invalidates when runtime-check/SCEV-sensitive state exists.
- Key algorithm notes: the code distinguishes invariant, affine AddRec, forked/select/phi-derived pointers; computes access intervals with `getStartAndEndForAccess`; groups pointers by alias/dependence partitions to reduce runtime checks; and classifies dependences into `NoDep`, `Unknown`, `IndirectUnsafe`, `InvariantUnsafe`, forward/backward variants, plus store-load-forwarding hazards.
- Risks: this file is assumption-heavy. Soundness depends on no-wrap reasoning (`isNoWrap`), dereferenceability/assume handling, loop guards, address-space equality, and conservative fallback when SCEV cannot prove enough. Heuristics like forked-SCEV depth, pointer grouping, stride versioning, and forwarding-conflict detection affect profitability and can change behavior materially.
- Study notes: read in this order: `LoopAccessInfo::analyzeLoop` for the high-level pipeline, `AccessAnalysis` for runtime-check eligibility/grouping, `MemoryDepChecker::isDependent` for dependence classification, then the helper routines for SCEV interval/bounds reasoning.

## `sources/llvm-project/llvm/lib/Analysis/LoopAnalysisManager.cpp`
- Purpose: wires the new pass manager’s loop analysis cache to function-level invalidation and standard loop analysis dependencies.
- Important symbols: explicit template instantiations for `AnalysisManager<Loop, LoopStandardAnalysisResults &>` and its proxies; `LoopAnalysisManagerFunctionProxy::Result::invalidate`; `getLoopPassPreservedAnalyses`; `LoopAnalysisManagerFunctionProxy::run`.
- Dependencies: uses `LoopInfo` to enumerate loop keys, `FunctionAnalysisManager` invalidation, and standard analyses like AA, AssumptionCache, DominatorTree, ScalarEvolution, and optional `MemorySSA`.
- Integration role: if function-level state invalidates critical loop dependencies, it forcibly clears per-loop cached analysis results; otherwise it propagates refined `PreservedAnalyses` into each cached loop result in postorder. This is the bridge that keeps loop analysis caches coherent across function passes.
- Risks: invalidation correctness is the whole point here. The code deliberately nulls `InnerAM` after destructive invalidation, so misuse after invalidation would be dangerous. It also assumes loop objects remain valid as cache keys even if `LoopInfo` becomes stale.
- Study notes: compare the two paths in `invalidate`: full cache wipe on major invalidation versus selective inner invalidation with optional preserved-set adjustment from outer-analysis proxy mappings.

## `sources/llvm-project/llvm/lib/Analysis/LoopCacheAnalysis.cpp`
- Purpose: estimates cache-footprint cost of loop nests by grouping memory references with temporal/spatial reuse and computing per-loop cache-line usage heuristics.
- Important configuration: hidden `default-trip-count` fallback for unknown trip counts and `temporal-reuse-threshold` for reuse grouping sensitivity.
- Important symbols: `IndexedReference` encapsulates a delinearized memory reference; `hasSpacialReuse`, `hasTemporalReuse`, `computeRefCost`, and `delinearize` implement reuse/cost logic. `CacheCost` builds reference groups, computes loop costs, and exposes `getCacheCost`.
- Dependencies: relies on `ScalarEvolution`, `LoopInfo`, `Delinearization`, `DependenceAnalysis`, `AliasAnalysis`, `TargetTransformInfo` cache-line size, and breadth-first traversal of loop nests.
- Integration role: `LoopCachePrinterPass` computes `DependenceInfo` for a loop and prints heuristic cache costs. The analysis only handles single-innermost-loop nests and mostly simple affine/delinearizable array accesses.
- Risks: strongly heuristic. Unknown trip counts use a default; cost model saturates/invalidates when non-constant; one-dimensional fallback is narrow; spatial reuse requires constant last-subscript deltas; temporal reuse depends on precise dependence distances. The FIXME in grouping notes that opposite-direction accesses can be under-costed.
- Study notes: follow `CacheCost::calculateCacheFootprint` first, then `populateReferenceGroups`, then `IndexedReference::computeRefCost`. The design is “group reusable references, then sum representative costs”.

## `sources/llvm-project/llvm/lib/Analysis/LoopInfo.cpp`
- Purpose: implementation of natural loop discovery utilities and most `Loop` query/manipulation helpers used throughout LLVM.
- Important symbols: invariance/hoisting helpers (`isLoopInvariant`, `makeLoopInvariant`), induction/bounds helpers (`getCanonicalInductionVariable`, `getInductionVariable`, `LoopBounds`, `getBounds`, `isCanonical`), structural checks (`isLCSSAForm`, `isLoopSimplifyForm`, `isSafeToClone`), metadata helpers (`getLoopID`, `setLoopID`, `addStringLoopAttribute`, `isAnnotatedParallel`), and loop-erasure support via `UnloopUpdater`.
- Dependencies: uses `ScalarEvolution`, `InductionDescriptor`, `LoopNestAnalysis::skipEmptyBlockUntil`, `MemorySSAUpdater`, dominance, metadata/DebugLoc utilities, and generic loop-info infrastructure.
- Integration role: foundational loop API for analyses and transforms. It supports legality queries, metadata preservation/update, loop deletion/reparenting, debug/printing, and the `LoopAnalysis`/legacy `LoopInfoWrapperPass` pass-manager surfaces.
- Risks: many helpers encode structural assumptions such as simplify form, rotated form, unique exit/latch, or valid metadata shape. `makeLoopInvariant` deliberately strips metadata when hoisting because control dependence can invalidate it; callers must preserve/update other analyses like MemorySSA and ScalarEvolution carefully.
- Study notes: the file mixes public loop query API with mutation/maintenance logic. For research, separate it mentally into: invariance/IV reasoning, loop metadata handling, LCSSA/structure predicates, and `LoopInfo::erase`/`UnloopUpdater` CFG maintenance.

## `sources/llvm-project/llvm/lib/Analysis/LoopNestAnalysis.cpp`
- Purpose: analyzes loop nests, especially whether adjacent loops form a perfect nest and what code structurally intervenes between them.
- Important symbols: `LoopNest`, `arePerfectlyNested`, `analyzeLoopNestForPerfectNest`, `getInterveningInstructions`, `getPerfectLoops`, `getMaxPerfectDepth`, and utility `skipEmptyBlockUntil`.
- Dependencies: uses breadth-first/depth-first traversal, `Loop` structural queries, `ScalarEvolution` loop bounds, `ValueTracking::isSafeToSpeculativelyExecute`, and guard/latch compare inspection.
- Integration role: packages an outermost loop plus descendants into a nest summary and provides a printer pass. It is a structural analysis other loop optimizations can query when they require perfect nesting.
- Risks: deliberately strict. It requires simplify/rotated form, single-child nesting, specific guard/latch flow, and only “safe” instructions around the inner loop. If bounds are unknown or extra code appears in headers/latches/preheaders/exit, it degrades to imperfect or invalid.
- Study notes: understand `checkLoopsStructure` first; it defines the CFG shape contract. Then read `checkSafeInstruction`, which defines the allowed non-loop-body instructions that still preserve “perfect nest” status.

## `sources/llvm-project/llvm/lib/Analysis/LoopPass.cpp`
- Purpose: legacy loop pass manager implementation for the old pass manager, including loop queueing, pass execution, verification, and printing support.
- Important symbols: `PrintLoopPassWrapper`, `LPPassManager`, `LoopPass::preparePassManager`, `LoopPass::assignPassManager`, `LoopPass::skipLoop`, and `LCSSAVerificationPass`.
- Dependencies: depends on `LoopInfoWrapperPass`, `DominatorTreeWrapperPass`, old pass-manager infrastructure, opt-bisect, pass timing/profiling, and printing utilities.
- Integration role: builds a reverse-program-order loop queue, runs all contained loop passes over each current loop, tracks loop deletion via `markLoopAsDeleted`, verifies loop health/LCSSA, and manages preserved-analysis bookkeeping in the old PM pipeline.
- Risks: mutation-sensitive queue management is subtle. Deleting loops mid-pipeline requires careful handling of `CurrentLoop`, `LQ`, and pass lifetime. Verification is partly debug-only, so some invariants rely on pass discipline in release builds.
- Study notes: the central control flow is `LPPassManager::runOnFunction`. It shows the old-PM execution model: initialize all passes, iterate loops from the queue, run every pass on the current loop, handle deletion, then finalize.

## `sources/llvm-project/llvm/lib/Analysis/LoopUnrollAnalyzer.cpp`
- Purpose: estimates simplification effects from loop unrolling by symbolically evaluating instructions at a chosen iteration and recording constants or simplified addresses.
- Important symbols: `UnrolledInstAnalyzer::simplifyInstWithSCEV`, `visitBinaryOperator`, `visitLoad`, `visitCastInst`, `visitCmpInst`, `visitPHINode`, and `visitInstruction`. Internal maps `SimplifiedValues` and `SimplifiedAddresses` are the main state.
- Dependencies: relies on `ScalarEvolution` and `SCEVAddRecExpr` for per-iteration evaluation, plus `InstructionSimplify` and `ConstantFolding` for folding arithmetic/comparisons/loads.
- Integration role: a lightweight cost-model helper rather than a transform. It predicts whether unrolling exposes constants, folds address arithmetic, or removes loop-invariant costs.
- Risks: intentionally approximate. Address-based compare simplification notes a correctness caveat for unsigned predicates without nowrap tracking, but the comment limits this to modeling use. Load folding only handles constant globals with definitive initializers.
- Study notes: the core trick is converting an AddRec at `IterationNumber` into either a constant or a `(base, constant offset)` pair. That recovered address information then feeds load and compare simplification even when the full pointer is not a constant.

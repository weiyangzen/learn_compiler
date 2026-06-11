## `sources/llvm-project/llvm/include/llvm/Analysis/MLInlineAdvisor.h`
- Purpose: declares an `InlineAdvisor` specialization that drives inlining with an ML model plus fallback/default advice, and an `MLInlineAdvice` type that records post-inline outcomes.
- Important symbols: `MLInlineAdvisor`, `MLInlineAdvice`, `getAdviceImpl`, `getMandatoryAdvice`, `getAdviceFromModel`, `onPassEntry/onPassExit`, `onSuccessfulInlining`, `getCachedFPI`, `getInitialFeatureMap`, `ForceStop`, `FPICache`, `FunctionLevels`, `DeadFunctions`.
- Dependencies: builds on `InlineAdvisor`, `LazyCallGraph`, `FunctionPropertiesAnalysis`, `MLModelRunner`, `OptimizationRemarkEmitter`, and `ProfileSummaryInfo`; caches `FunctionPropertiesInfo` in `std::map` specifically for stable references.
- Integration role: sits in the inliner pipeline, tracks SCC/call graph state, exposes feature tensors to a model runner, and couples advice objects with actual inline success/failure bookkeeping.
- Risks/study notes: this header exposes substantial mutable cross-pass state (`CurrentIRSize`, node/edge counters, dead-function tracking, caches), so correctness depends on tight lifecycle discipline; `MLInlineAdvice` snapshots caller FPI pre-inline and can restore/update cache on failure, which is a key consistency hook to study in the implementation.

## `sources/llvm-project/llvm/include/llvm/Analysis/MLModelRunner.h`
- Purpose: minimal abstraction for evaluating ML models from LLVM analyses/passes using tensor-shaped inputs.
- Important symbols: `MLModelRunner`, `evaluate<T>()`, `getTensor<T>()`, `getTensorUntyped`, `setUpBufferForTensor`, `switchContext`, and `Kind` (`Release`, `Development`, `NoOp`, `Interactive`).
- Dependencies: uses `TensorSpec`, `PassManager` types, and `LLVMContext`; tensor storage is raw `void *` plus owned backing buffers.
- Integration role: provides the common interface consumed by ML-driven analyses such as inlining; subclasses only implement `evaluateUntyped()`.
- Risks/study notes: the API relies on unchecked `reinterpret_cast`, so feature ordering/type/shape consistency is an ABI contract rather than a type-safe one; `OwnedBuffers` is declared as `std::vector<std::vector<char *>>`, which is unusual enough to verify in implementation or generated docs because buffer-size math is central here.

## `sources/llvm-project/llvm/include/llvm/Analysis/MemDerefPrinter.h`
- Purpose: declares a simple function pass that prints dereferenceability-related analysis results.
- Important symbols: `MemDerefPrinterPass`, constructor taking `raw_ostream &`, `run(Function &, FunctionAnalysisManager &)`.
- Dependencies: only depends on the new pass manager surface from `llvm/IR/PassManager.h`.
- Integration role: debug/inspection printer pass for analysis output rather than a transformation.
- Risks/study notes: semantics are entirely in the unseen `run` body; this header only establishes that it is required-pass style and stream-oriented.

## `sources/llvm-project/llvm/include/llvm/Analysis/MemoryBuiltins.h`
- Purpose: central declaration surface for identifying allocation/free builtins and for statically or dynamically reasoning about object sizes/offsets.
- Important symbols: allocation classifiers (`isAllocationFn`, `isAllocLikeFn`, `isReallocLikeFn`, `getFreedOperand`, `getAllocSize`, `getAllocationFamily`), `ObjectSizeOpts`, `getObjectSize`, `getBaseObjectSize`, `lowerObjectSizeCall`, `ObjectSizeOffsetVisitor`, `ObjectSizeOffsetEvaluator`, `SizeOffsetAPInt`, `OffsetSpan`, `SizeOffsetValue`.
- Dependencies: touches many IR/value forms (`AllocaInst`, `LoadInst`, `PHINode`, `GEPOperator`, intrinsics), `TargetLibraryInfo`, `AAResults`, `DataLayout`, and `IRBuilder`.
- Integration role: shared substrate for alias analysis, bounds/objectsize lowering, optimization legality, and abstract interpretation over allocator behavior.
- Risks/study notes: this header mixes pure queries with IR-generating evaluators, so callers must understand whether they want compile-time-only reasoning (`ObjectSizeOffsetVisitor`) or code synthesis (`ObjectSizeOffsetEvaluator`); `ObjectSizeOpts::Mode` changes merge semantics materially and is easy to misuse.

## `sources/llvm-project/llvm/include/llvm/Analysis/MemoryDependenceAnalysis.h`
- Purpose: declares lazy, cached memory dependence analysis returning local or non-local clobber/def information for memory operations.
- Important symbols: `MemDepResult` with `Clobber/Def/NonLocal/NonFuncLocal/Unknown`, `NonLocalDepEntry`, `NonLocalDepResult`, `MemoryDependenceResults`, `getDependency`, `getNonLocalCallDependency`, `getNonLocalPointerDependency`, `removeInstruction`, `invalidateCachedPointerInfo`, `getPointerDependencyFrom`, `getInvariantGroupPointerDependency`, wrapper/analysis pass types.
- Dependencies: relies on `AliasAnalysis`, `MemoryLocation`, `PredIteratorCache`, `DominatorTree`, `AssumptionCache`, `TargetLibraryInfo`, and `EarliestEscapeAnalysis`.
- Integration role: supplies higher-level passes with “what memory op defines/clobbers this access?” answers, using multiple caches plus reverse maps to keep removals coherent.
- Risks/study notes: the cache topology is complex (`LocalDeps`, non-local pointer deps, reverse maps, dirty entries); incremental invalidation correctness is the main thing to inspect in implementation. `MemDepResult::Invalid` is intentionally internal cache state, not a public result kind.

## `sources/llvm-project/llvm/include/llvm/Analysis/MemoryLocation.h`
- Purpose: defines the canonical memory-region descriptor used by alias analysis and memory analyses.
- Important symbols: `LocationSize` (precise vs upper-bound vs after-pointer/before-or-after-pointer), `MemoryLocation` (`Ptr`, `Size`, `AATags`), `get(...)` factories for loads/stores/atomics/memintrinsics/call arguments, `getAfter`, `getBeforeOrAfter`, `getWithNewPtr`, `getWithoutAATags`, `DenseMapInfo` specializations.
- Dependencies: uses metadata/AAMD tags and `TypeSize`; factory APIs depend on IR instruction classes and `TargetLibraryInfo`.
- Integration role: shared value object passed through AA, MemorySSA, MemDep, and object-size logic.
- Risks/study notes: `LocationSize` encodes precision/scalable/unknown state into bits, so raw comparisons are meaningful only through the provided API; the distinction between precise and imprecise upper bounds is essential for sound alias reasoning.

## `sources/llvm-project/llvm/include/llvm/Analysis/MemoryProfileInfo.h`
- Purpose: utilities for memprof metadata and for building a trie of call-stack contexts to derive allocation-type hints.
- Important symbols: `metadataIncludesAllContextSizeInfo`, `buildCallstackMetadata`, `getMIBStackNode`, `getMIBAllocType`, `removeAnyExistingAmbiguousAttribute`, `addAmbiguousAttribute`, `CallStackTrie`, `buildAndAttachMIBMetadata`, `addSingleAllocTypeAttribute`, templated `CallStack`.
- Dependencies: uses `MDNode`, `ModuleSummaryIndex` memprof types such as `AllocationType` and `ContextTotalSize`, plus `OptimizationRemarkEmitter`.
- Integration role: bridges profiled allocation contexts to IR metadata/attributes for later optimization and ThinLTO summary handling.
- Risks/study notes: `CallStackTrie` folds multiple contexts into bitmask-typed trie nodes, so ambiguity handling is a core concern; the header shows distinct behavior when rebuilding from existing metadata versus fresh profile match, which is likely where heuristics live.

## `sources/llvm-project/llvm/include/llvm/Analysis/MemorySSA.h`
- Purpose: defines LLVM’s memory-SSA IR overlay, walkers, iterators, verification, and analysis/pass wrappers.
- Important symbols: `MemoryAccess`, `MemoryUseOrDef`, `MemoryUse`, `MemoryDef`, `MemoryPhi`, `MemorySSA`, `MemorySSAWalker`, `DoNothingMemorySSAWalker`, `upward_defs_iterator`, `def_chain_iterator`, `ensureOptimizedUses`, `locallyDominates`, `verifyMemorySSA`, `MemorySSAAnalysis`, `MemorySSAWrapperPass`.
- Dependencies: built atop `AliasAnalysis`, `MemoryLocation`, `PHITransAddr`, dominators, intrusive lists, and LLVM `User`/`DerivedUser` infrastructure.
- Integration role: represents memory state flow as SSA values for loads/stores/calls, enabling clobber walks and update-friendly alias-sensitive optimization infrastructure.
- Risks/study notes: there are two distinct link structures: defining-access chains and optional optimized links; clients must understand which chain they want. `MemoryPhi` guarantees one phi per block and forbids def-side disambiguation on RHS for SSA connectivity reasons.

## `sources/llvm-project/llvm/include/llvm/Analysis/MemorySSAUpdater.h`
- Purpose: declares the incremental updater for MemorySSA under insertion, deletion, movement, CFG rewrites, and cloning.
- Important symbols: `MemorySSAUpdater`, `insertDef`, `insertUse`, `removeEdge`, `updateForClonedLoop`, `applyUpdates`, `moveBefore`, `moveAfter`, `moveToPlace`, `createMemoryAccessInBB`, `removeMemoryAccess`, `removeBlocks`, `changeToUnreachable`.
- Dependencies: tightly coupled to `MemorySSA`, `DominatorTree`, `CFGDiff` updates, `ValueMap`, and loop cloning helpers.
- Integration role: the sanctioned mutator layer for keeping MemorySSA valid during transforms; public API encapsulates phi insertion, renaming, and fixups that are hard to do manually.
- Risks/study notes: comments explicitly warn that direct DIY MemorySSA mutation is error-prone; updater internals track inserted phis with `WeakVH` and maintain non-optimized phi sets, indicating substantial deferred cleanup and trivial-phi elimination behavior to inspect.

## `sources/llvm-project/llvm/include/llvm/Analysis/ModelUnderTrainingRunner.h`
- Purpose: declares a TFLite-backed `MLModelRunner` used in “development” mode for evaluating models during training/experimentation.
- Important symbols: `ModelUnderTrainingRunner`, `createAndEnsureValid`, `extraOutputsForLoggingSpecs`, `getUntypedExtraOutputValue`, `lastEvaluationResult`, `isValid`, `evaluateUntyped`.
- Dependencies: only available under `LLVM_HAVE_TFLITE`; depends on `TFUtils`/`TFModelEvaluator`, `TensorSpec`, and `LLVMContext`.
- Integration role: concrete runner for loading/evaluating a saved model converted to TFLite, with extra outputs preserved for logging/debugging.
- Risks/study notes: compilation is configuration-gated, so any consumers must tolerate its absence; the API caches the last evaluation result, meaning callers can inspect auxiliary outputs after inference without re-running.

## `sources/llvm-project/llvm/include/llvm/Analysis/ModuleDebugInfoPrinter.h`
- Purpose: declares a module pass that prints debug-info inventory for a module.
- Important symbols: `ModuleDebugInfoPrinterPass`, internal `DebugInfoFinder Finder`, `run(Module &, ModuleAnalysisManager &)`.
- Dependencies: `llvm/IR/DebugInfo.h` and new PM types.
- Integration role: analysis/debug printer for module-level DI structures.
- Risks/study notes: the persistent `Finder` member suggests `run` probably repopulates reusable state; worth checking implementation for reset behavior if reused across modules.

## `sources/llvm-project/llvm/include/llvm/Analysis/ModuleSummaryAnalysis.h`
- Purpose: interface for building and exposing `ModuleSummaryIndex` data for LTO/ThinLTO workflows.
- Important symbols: `buildModuleSummaryIndex`, `ModuleSummaryIndexAnalysis`, `ModuleSummaryIndexWrapperPass`, `ImmutableModuleSummaryIndexWrapperPass`, `createModuleSummaryIndexWrapperPass`, `mayHaveMemprofSummary`.
- Dependencies: uses `ModuleSummaryIndex`, `BlockFrequencyInfo`, `ProfileSummaryInfo`, optional `StackSafetyInfo`, and both old/new pass managers.
- Integration role: computes summary indices either directly or as analyses/wrapper passes; optional callbacks allow reuse of already-computed per-function analysis.
- Risks/study notes: the direct builder accepts callback hooks for BFI and stack safety, so summary precision and cost depend on caller wiring; `mayHaveMemprofSummary` is a consistency hook between summary generation and ThinLTO backend behavior.

## `sources/llvm-project/llvm/include/llvm/Analysis/MustExecute.h`
- Purpose: provides loop-safety and must-execute reasoning, plus an iterator-based explorer for “must be executed contexts”.
- Important symbols: `LoopSafetyInfo`, `SimpleLoopSafetyInfo`, `ICFLoopSafetyInfo`, `mayContainIrreducibleControl`, `MustBeExecutedIterator`, `MustBeExecutedContextExplorer`, `ExplorationDirection`, printer passes.
- Dependencies: relies on dominator/post-dominator/loop analyses, `InstructionPrecedenceTracking`, EH personality support, and implicit-control-flow tracking helpers.
- Integration role: supports legality checks for motion/speculation and context exploration around a program point, including inter-block exploration depending on configured analyses.
- Risks/study notes: several APIs are explicitly cache-sensitive and become undefined if CFG or throwing behavior changes without recomputation; `MustBeExecutedContextExplorer` trades precision for available analyses and configured exploration flags.

## `sources/llvm-project/llvm/include/llvm/Analysis/NoInferenceModelRunner.h`
- Purpose: declares a no-op `MLModelRunner` used to hold feature buffers without executing inference.
- Important symbols: `NoInferenceModelRunner`, `classof`, overridden `evaluateUntyped` that unconditionally `llvm_unreachable`.
- Dependencies: depends on `MLModelRunner`, `TensorSpec`, `LLVMContext`.
- Integration role: supports logging/default-policy data collection in development flows where feature capture is needed but model execution is not.
- Risks/study notes: any accidental call to `evaluate()` is a hard programmer error; consumers must branch on runner kind or execution mode correctly.

## `sources/llvm-project/llvm/include/llvm/Analysis/ObjCARCAliasAnalysis.h`
- Purpose: declares an ARC-aware alias analysis result using Objective-C runtime semantics.
- Important symbols: `objcarc::ObjCARCAAResult`, `alias`, `getModRefInfoMask`, `getMemoryEffects`, `getModRefInfo`, and analysis pass `ObjCARCAA`.
- Dependencies: layered on generic `AliasAnalysis`, plus `DataLayout`.
- Integration role: refines alias/modref queries for ARC-related calls and patterns, improving optimizer precision in ObjC ARC code.
- Risks/study notes: the file-level warning matters: behavior depends on hardcoded function names and ARC usage conventions, so IR canonicalization that obscures those conventions can reduce correctness or precision.

## `sources/llvm-project/llvm/include/llvm/Analysis/ObjCARCAnalysisUtils.h`
- Purpose: common ARC analysis helpers for classifying values, tracking RC identity, caching metadata-kind IDs, and detecting ARC-relevant modules.
- Important symbols: `EnableARCOpts`, `ModuleHasARC`, `GetUnderlyingObjCPtr`, `GetUnderlyingObjCPtrCached`, `GetRCIdentityRoot`, `GetArgRCIdentityRoot`, `IsPotentialRetainableObjPtr`, `GetCallSiteClass`, `IsObjCIdentifiedObject`, `ARCMDKindCache`.
- Dependencies: uses `ObjCARCInstKind`, `ValueTracking`, IR constants/module/value handles, and optionally `AAResults`.
- Integration role: lightweight shared utility layer for ARC optimizations and analyses to normalize retain/release targets and metadata handling.
- Risks/study notes: many helpers deliberately know about forwarding ARC calls and special global/section names; those are semantic shortcuts, not general pointer rules. Cache invalidation for `GetUnderlyingObjCPtrCached` relies on value handles remaining alive.

## `sources/llvm-project/llvm/include/llvm/Analysis/ObjCARCInstKind.h`
- Purpose: defines the ARC instruction-kind taxonomy and core classification predicates.
- Important symbols: `ARCInstKind` enum, `IsUser`, `IsRetain`, `IsAutorelease`, `IsForwarding`, `IsNoopOnNull`, `IsAlwaysTail`, `IsNoThrow`, `CanInterruptRV`, `GetFunctionClass`, `GetBasicARCInstKind`, `GetARCInstKind`, `CanDecrementRefCount`.
- Dependencies: depends only on IR instruction/function types.
- Integration role: foundational classifier used by ARC analyses/optimizations to reason about equivalence classes of runtime and user operations rather than raw IR instructions.
- Risks/study notes: `GetBasicARCInstKind` is intentionally fast and conservative, only inspecting direct called functions on `CallInst`; callers needing full classification should use `GetARCInstKind`.

## `sources/llvm-project/llvm/include/llvm/Analysis/ObjCARCUtil.h`
- Purpose: small utility layer around ARC attached-call operand bundles and retain/autoreleased-return-value marker conventions.
- Important symbols: `getRVMarkerModuleFlagStr`, `hasAttachedCallOpBundle`, `getAttachedARCFunction`, `attachedCallOpBundleNeedsMarker`, `isRetainOrClaimRV`, `getAttachedARCFunctionKind`.
- Dependencies: uses `ObjCARCInstKind`, `Function`, `CallBase`, and operand-bundle support in `LLVMContext`.
- Integration role: helps codegen/optimization distinguish ARC attached-call lowering details, especially marker-vs-no-marker behavior.
- Risks/study notes: attached-call handling assumes bundle input 0 is a `Function *`; `hasAttachedCallOpBundle` explicitly treats void-return calls specially because optimizations may erase meaningful return use.

## `sources/llvm-project/llvm/include/llvm/Analysis/OptimizationRemarkEmitter.h`
- Purpose: analysis/service object for emitting optimization remarks with optional hotness.
- Important symbols: `OptimizationRemarkEmitter`, constructors including on-demand `OptimizationRemarkEmitter(const Function *)`, `emit`, `enabled`, `allowExtraAnalysis`, `OptimizationRemarkEmitterWrapperPass`, `OptimizationRemarkEmitterAnalysis`, `ore::NV`, `ore::setIsVerbose`, `ore::setExtraArgs`.
- Dependencies: uses `BlockFrequencyInfo`, diagnostics infrastructure, pass managers, and `LLVMRemarkStreamer`/diag handler access through `LLVMContext`.
- Integration role: standard channel for passes to report performed/missed optimizations while optionally piggybacking on BFI for hotness filtering.
- Risks/study notes: the on-demand constructor may be expensive when hotness is requested because it computes BFI; passes should prefer the analysis result when available. The templated `emit` avoids building remarks unless some remark sink is enabled.

## `sources/llvm-project/llvm/include/llvm/Analysis/OverflowInstAnalysis.h`
- Purpose: declares helpers for recognizing specific multiply-with-overflow plus zero-check idioms.
- Important symbols: `isCheckForZeroAndMulWithOverflow(Value *Op0, Value *Op1, bool IsAnd, Use *&Y)` and its overload without `Y`.
- Dependencies: only forward-declares `Use` and `Value`.
- Integration role: pattern-recognition helper likely used by folds/simplifications around overflow intrinsics.
- Risks/study notes: the recognized forms are very specific, including `select`/`and` and `or`-style variants plus `xor true`; this is a narrow matcher, not a general overflow analysis facility.

## `sources/llvm-project/llvm/include/llvm/Analysis/PHITransAddr.h`
- Purpose: stack-friendly object for tracking an address expression while translating it across CFG edges through PHIs.
- Important symbols: `PHITransAddr`, `needsPHITranslationFromBlock`, `isPotentiallyPHITranslatable`, `translateValue`, `translateWithInsertion`, `verify`, `InstInputs`.
- Dependencies: uses `DataLayout`, optional `TargetLibraryInfo`, `AssumptionCache`, dominators, and IR instructions.
- Integration role: utility used by memory analyses when walking backwards across predecessors and needing predecessor-specific pointer expressions.
- Risks/study notes: translation may require materializing new instructions (`translateWithInsertion`), so callers must distinguish pure query vs mutating recovery; correctness hinges on maintaining `InstInputs` for subexpressions that need translation.

## `sources/llvm-project/llvm/include/llvm/Analysis/Passes.h`
- Purpose: legacy factory declarations for a few analysis passes.
- Important symbols: `createLazyValueInfoPass`, `createDependenceAnalysisWrapperPass`, `createRegionInfoPass`.
- Dependencies: only forward declarations of pass base classes plus `LLVM_ABI`.
- Integration role: compatibility surface for old pass-manager construction.
- Risks/study notes: this header is intentionally thin and legacy-oriented; no new-PM counterparts are declared here.

## `sources/llvm-project/llvm/include/llvm/Analysis/PhiValues.h`
- Purpose: lazily computes and caches the non-phi underlying values reachable through phi graphs in a function.
- Important symbols: `PhiValues`, `ValueSet`, `getValuesForPhi`, `invalidateValue`, `releaseMemory`, `DepthMap`, `NonPhiReachableMap`, `ReachableMap`, `PhiValuesCallbackVH`, analysis/printer/wrapper pass classes.
- Dependencies: uses `DenseMap`, `DenseSet`, `SmallSetVector`, `ValueHandle`, and both old/new pass manager APIs.
- Integration role: reusable analysis for passes that need flattened phi provenance without repeatedly traversing SCCs.
- Risks/study notes: cache correctness depends on explicit invalidation when phi operands change; the callback handle protects against deleted/replaced values, but operand mutation without notification is documented as unsupported.

## `sources/llvm-project/llvm/include/llvm/Analysis/PostDominators.h`
- Purpose: declares post-dominator tree analysis, printer, wrapper pass, and graph traits.
- Important symbols: `PostDominatorTree`, `dominates(const Instruction *, const Instruction *)`, `PostDominatorTreeAnalysis`, `PostDominatorTreePrinterPass`, `PostDominatorTreeWrapperPass`, `createPostDomTree`, `GraphTraits<PostDominatorTree *>`.
- Dependencies: extends `PostDomTreeBase<BasicBlock>` from dominator infrastructure and exposes both old/new PM integration.
- Integration role: standard post-dominance analysis for control-flow reasoning and consumers like must-execute exploration.
- Risks/study notes: instruction-level `dominates` has same-block ordering semantics spelled out here; invalidation is explicit in the new PM result.

## `sources/llvm-project/llvm/include/llvm/Analysis/ProfileSummaryInfo.h`
- Purpose: immutable profile-summary analysis for hot/cold threshold queries over modules, functions, blocks, and call sites.
- Important symbols: `ProfileSummaryInfo`, `refresh`, `hasProfileSummary`, `hasSampleProfile`, `getProfileCount`, `isFunctionEntryHot/Cold`, `isFunctionHotInCallGraph`, `isHotCount`, `isColdCount`, percentile-based variants, wrapper/analysis/printer passes.
- Dependencies: uses `ProfileSummary`, `Function`/`CallBase`, `BlockFrequencyInfo`, `BlockFrequency`, and optional `MachineFunction` specialization declaration.
- Integration role: shared hotness oracle for optimization heuristics, remark emission, and profile-guided decisions.
- Risks/study notes: many queries degrade to “unknown” by returning `false`, so callers must understand false does not always mean cold; threshold caching and summary-kind checks are central to behavior.

## `sources/llvm-project/llvm/include/llvm/Analysis/PtrUseVisitor.h`
- Purpose: provides an iterative `InstVisitor`-style framework for walking instruction uses of a pointer, with offset tracking and escape/abort reporting.
- Important symbols: `detail::PtrUseVisitorBase`, `PtrInfo`, `UseToVisit`, `enqueueUsers`, `adjustOffsetForGEP`, templated `PtrUseVisitor<DerivedT>`, `visitPtr`, default handlers for stores/casts/GEPs/calls/intrinsics.
- Dependencies: uses `DataLayout`, `APInt`, `PointerIntPair`, `SmallPtrSet`, `InstVisitor`, pointer/intrinsic IR classes.
- Integration role: reusable substrate for analyses over alloca/global/argument pointer use graphs, including simple escape analysis.
- Risks/study notes: traversal is per-`Use`, not per-`User`, so the same instruction may be visited multiple times with different offsets; only some intrinsics are treated as non-escaping, and unknown pointer arithmetic can clear offset knowledge.

## `sources/llvm-project/llvm/lib/Analysis/MLInlineAdvisor.cpp`
- Purpose: Implements the ML-backed `InlineAdvisor` bridge for LLVM’s inliner, supporting either an embedded AOT model (`ReleaseModeModelRunner`) or an interactive runtime channel (`InteractiveModelRunner`).
- Important symbols/configuration: `getReleaseModeAdvisor`, `MLInlineAdvisor`, `MLInlineAdvice`, `DecisionName`/`DefaultDecisionName`/`RewardName`, `SizeIncreaseThreshold`, `SkipPolicy`, `ModelSelector`, `InteractiveChannelBaseName`, `InteractiveIncludeDefault`, `StopImmediatelyForTest`.
- Dependencies: Relies on `ModuleAnalysisManager`, `LazyCallGraph`, `ProfileSummaryAnalysis`, `FunctionPropertiesAnalysis`, `TargetIRAnalysis`, `OptimizationRemarkEmitter`, `DominatorTreeAnalysis`, inline-cost feature helpers, and optionally `IR2VecVocabAnalysis`.
- Integration role: Builds the tensor feature map, tracks module-wide state (`NodeCount`, `EdgeCount`, IR size, callsite “height”), populates tensors in `getAdviceImpl`, and updates internal state after inlining via `onSuccessfulInlining`. `MLInlineAdvice` emits optimization remarks and preserves/update analysis state around attempted/successful inlines.
- Risks: Feature ordering is ABI-like and tightly coupled to model expectations via macro-generated indices. State maintenance around SCC splits/merges, callee deletion, and cached `FunctionPropertiesInfo` is subtle. `ForceStop` hard-disables further ML tracking once IR growth exceeds `SizeIncreaseThreshold`. `reportContextForRemark()` reads every tensor as `int64_t`, which looks unsafe if optional IR2Vec float embeddings are present.
- Study notes: Read constructor logic first: it precomputes `FunctionLevels` from SCCs and extends the feature map for IR2Vec/default-decision cases. Then trace `getAdviceImpl` for the actual decision path and `onPassEntry`/`onPassExit` for how cgscc pipeline mutations are reflected in module features.

## `sources/llvm-project/llvm/lib/Analysis/MemDerefPrinter.cpp`
- Purpose: A diagnostic printer pass that reports which load pointer operands in a function are provably dereferenceable, and whether they are also aligned.
- Important symbols/configuration: `MemDerefPrinterPass::run`, `isDereferenceablePointer`, `isDereferenceableAndAlignedPointer`.
- Dependencies: Uses `instructions(F)` iteration, `LoadInst`, `DataLayout`, and helpers from `llvm/Analysis/Loads.h`.
- Integration role: Pure reporting pass; it does not compute reusable analysis state and returns `PreservedAnalyses::all()`.
- Risks: Only examines `LoadInst`; stores/calls/intrinsics are ignored. Output may contain duplicate pointer values because `Deref` is a vector, while aligned results are deduplicated via `SmallPtrSet`.
- Study notes: This is a thin consumer of the dereferenceability helpers, useful mainly as an example of how those APIs are queried against a function’s IR and `DataLayout`.

## `sources/llvm-project/llvm/lib/Analysis/MemoryBuiltins.cpp`
- Purpose: Centralizes recognition of allocation/free/reallocation routines and object-size reasoning, including both constant evaluation and IR-based dynamic expansion.
- Important symbols/configuration: `AllocationFnData`/`FreeFnData`, `AllocFnsTy`, `MallocFamily`, `getAllocationData*`, `getAllocSize`, `getAllocationFamily`, `getFreedOperand`, `getObjectSize`, `getBaseObjectSize`, `lowerObjectSizeCall`, `ObjectSizeOffsetVisitor`, `ObjectSizeOffsetEvaluator`, `ObjectSizeOffsetVisitorMaxVisitInstructions`.
- Dependencies: Heavy use of `TargetLibraryInfo`, function attributes (`AllocSize`, `AllocKind`, `AllocAlign`), `DataLayout`, `AliasAnalysis`, `ValueTracking`, `TargetFolder`, and IR building utilities.
- Integration role: Supplies reusable predicates (`isAllocationFn`, `isAllocLikeFn`, `isReallocLikeFn`), extracts allocation sizes/families/initial values, computes object bounds for optimizations, and lowers `llvm.objectsize` intrinsics either to constants or synthesized IR.
- Risks: Precision depends on large hardcoded `LibFunc` tables plus exact prototype checks. Many paths conservatively return unknown on overflow, dynamic arguments, scalable types, alias ambiguity, or visitation limits. `isMallocOrCallocLikeFn` is explicitly noted as behavior/name mismatched. The evaluator inserts temporary IR and assumptions, then must clean them up carefully on failure.
- Study notes: Separate the file mentally into three parts: allocation/free classification, constant object-size reasoning (`ObjectSizeOffsetVisitor`), and dynamic lowering (`ObjectSizeOffsetEvaluator`). The visitor’s `findLoadOffsetRange()` is a notable special case: it can reason backward through stores and `posix_memalign` under AA and dominance conditions.

## `sources/llvm-project/llvm/lib/Analysis/MemoryDependenceAnalysis.cpp`
- Purpose: Implements lazy, cached memory-dependence queries: for a memory operation, find the preceding local or non-local instruction it depends on.
- Important symbols/configuration: `MemoryDependenceResults`, `GetLocation`, `getDependency`, `getSimplePointerDependencyFrom`, `getCallDependencyFrom`, `getNonLocalCallDependency`, `getNonLocalPointerDependency`, `getNonLocalPointerDepFromBB`, cache/reverse-cache maps, `BlockScanLimit`, `BlockNumberLimit`, `CacheGlobalLimit`.
- Dependencies: Built on `AliasAnalysis`, `MemoryLocation`, `MemoryBuiltins` (`getFreedOperand`), `PHITransAddr`, `AssumptionAnalysis`, `TargetLibraryInfo`, `DominatorTreeAnalysis`, and predecessor caching.
- Integration role: Provides both local block scans and inter-block propagation with PHI translation, plus invalidation/update support when instructions are removed. It supports both the new pass manager (`MemoryDependenceAnalysis`) and legacy wrapper pass (`MemoryDependenceWrapperPass`).
- Risks: Correctness and performance hinge on cache coherence and reverse-map maintenance. Queries degrade to `Unknown` or conservative clobbers on scan/block limits, ordered atomics/volatiles, critical-edge PHI translation conflicts, or cache conflicts. Invariant-group and invariant-load special handling adds another correctness-sensitive path.
- Study notes: `GetLocation` defines the normalization boundary for the whole analysis. For behavior, read `getSimplePointerDependencyFrom()` first, then the non-local machinery. `removeInstruction()` is the key maintenance routine if you need to understand how cached results survive IR mutation.

## `sources/llvm-project/llvm/lib/Analysis/MemoryLocation.cpp`
- Purpose: Builds normalized `MemoryLocation` descriptors and `LocationSize` bounds for IR memory operations, intrinsics, and selected library calls.
- Important symbols/configuration: `LocationSize::print`, `MemoryLocation::get`, `getOrNone`, `getForSource`, `getForDest`, `getForArgument`, helper `getKnownTypeFromMaskedOp`.
- Dependencies: Uses `DataLayout`, `TargetLibraryInfo`, `IntrinsicInst`, `PatternMatch`, vector type utilities, and AA metadata (`AAMDNodes`).
- Integration role: This is a foundational utility for alias/memory analyses; it converts instructions and call arguments into pointer-plus-size summaries with either precise, upper-bound, `afterPointer`, or `beforeOrAfter` semantics.
- Risks: Precision falls back quickly when sizes are dynamic, multiple distinct pointer arguments may be written, operand bundles exist, or an intrinsic/libcall is not explicitly modeled. Some modeling is intentionally approximate (`upperBound`, `afterPointer`) rather than exact.
- Study notes: The most important entrypoint is `getForArgument()`: it contains the intrinsic/libcall-specific reasoning for memcpy/memset/lifetime/invariant/masked ops/ARM neon/matrix ops and string/memory libcalls. That logic explains most nontrivial `MemoryLocation` sizes seen elsewhere.

## `sources/llvm-project/llvm/lib/Analysis/MemoryProfileInfo.cpp`
- Purpose: Provides utilities for memprof metadata interpretation, call-stack trie construction, context pruning, and attaching allocation attributes/metadata to calls.
- Important symbols/configuration: CLI options `MemProfReportHintedSizes`, `MemProfKeepAllNotColdContexts`, `MinClonedColdBytePercent`, `MinCallsiteColdBytePercent`, `MinPercentMaxColdSize`, `MemProfKeepContextSizeInfo`, `MemProfUseAmbiguousAttributes`; helpers `metadataIncludesAllContextSizeInfo`, `buildCallstackMetadata`, `getMIBStackNode`, `getMIBAllocType`; core type `CallStackTrie`.
- Dependencies: Uses LLVM metadata APIs (`MDNode`, `MDString`, `ValueAsMetadata`), constants/types, and `OptimizationRemarkEmitter`.
- Integration role: Aggregates profile contexts into a trie, trims/prunes contexts based on cold/not-cold heuristics, converts hot to not-cold when cloning support is limited, and finally either adds a `memprof` function attribute or attaches `MD_memprof` plus optional “ambiguous” attributes and remarks.
- Risks: Metadata merging is intentionally simplistic (`getMergedMemProfMetadata`/`getMergedCallsiteMetadata` keep the first node). Heuristic pruning thresholds materially affect cloning pressure and what context detail survives. Behavior differs when rebuilding from existing metadata versus fresh profile input.
- Study notes: `buildAndAttachMIBMetadata()` is the best top-level entry. Then read `buildMIBNodes()` and `saveFilteredNewMIBNodes()` to understand how context trees are collapsed into the minimal metadata set LLVM wants to carry forward.

## `sources/llvm-project/llvm/lib/Analysis/DXILResource.cpp`
- Purpose: implements DXIL resource typing/binding analysis over LLVM IR handle intrinsics, plus legacy/new PM wrappers and printer passes.
- Key symbols:
  - `ResourceTypeInfo` derives `ResourceClass`/`ResourceKind` from DXIL target extension handle types and exposes queries like `isUAV`, `getTyped`, `getStruct`, `getCBufferSize`.
  - `ResourceInfo` materializes globals/metadata/annotation words for a bound resource.
  - `DXILResourceMap` discovers `dx_resource_handlefrombinding` calls, deduplicates resources, assigns per-class record IDs, and infers counter direction from `dx_resource_updatecounter`.
  - `DXILResourceBindingInfo` computes overlap/implicit-binding information via `hlsl::BindingInfoBuilder`.
- Dependencies/integration:
  - Relies heavily on DXIL ABI enums/types from `DXILABI.h` and target extension types such as `TextureExtType`, `RawBufferExtType`, `CBufferExtType`.
  - Consumes LLVM IR intrinsics/metadata APIs and `DataLayout` for buffer sizes/strides.
  - Exposes both analysis-manager analyses and legacy pass wrappers.
- Important behavior/configuration:
  - `createElementStruct` synthesizes canonical struct names like `RWTexture2D<float4>`-style wrappers.
  - CBuffer handling strips `PaddingExtType` recursively; there is transitional support for `LayoutExtType`.
  - Resource metadata encodes DXIL tag/value extension properties and annotation bitfields.
- Risks/study notes:
  - `getElementTypeNameForTemplate(ElementType::U64)` returns `"uint32_t"`; this looks suspicious for template naming.
  - `createDXILResourceBindingWrapperPassPass()` returns `new DXILResourceWrapperPass()` instead of a binding wrapper; visible likely bug.
  - Several paths are intentionally partial: update-counter/use tracing only recognizes explicit binding handles, not implicit binding; many enums use `llvm_unreachable`.
  - Sorting/resource dedup compares with a dummy `DataLayout`, so ordering is structural rather than target-specific.

## `sources/llvm-project/llvm/lib/Analysis/Delinearization.cpp`
- Purpose: reconstructs multidimensional subscripts/sizes from linearized SCEV access functions, mainly for loop/load-store analysis.
- Key symbols:
  - `collectParametricTerms`, `findArrayDimensions`, `computeAccessFunctions`, `delinearize`.
  - Fixed-size fallback: `findFixedSizeArrayDimensions` and `delinearizeFixedSizeArray`.
  - Safety helpers: `validateDelinearizationResult`, `getIndexExpressionsFromGEP`.
- Dependencies/integration:
  - Built entirely on `ScalarEvolution`, `SCEVDivision`, `LoopInfo`, IR GEP/type inspection.
  - Used by consumers like dependence analysis to avoid less precise MIV reasoning.
- Important behavior/configuration:
  - Hidden flag `-delinearize-use-fixed-size-array-heuristic` enables a fallback when parametric delinearization fails.
  - Parametric mode mines stride terms and multiplicative unknowns; fixed-size mode assumes constant affine steps and reconstructs dimension lengths by divisibility.
  - Validation checks non-negativity, subscript bounds, and injective offset reconstruction without signed overflow.
- Risks/study notes:
  - Fixed-size heuristic is explicitly lossy for cases like `B[i][2*j][k]`; recovered dimensions can be “plausible” but wrong.
  - Many paths require affine `SCEVAddRecExpr`; non-affine or undef-containing terms are rejected conservatively.
  - `getIndexExpressionsFromGEP` only handles nested array types and special-cases a dropped leading zero index.

## `sources/llvm-project/llvm/lib/Analysis/DemandedBits.cpp`
- Purpose: backward dataflow analysis computing which integer bits of each instruction/use are actually demanded.
- Key symbols:
  - `DemandedBits::performAnalysis` seeds live roots, propagates demanded masks backward, and tracks `DeadUses`.
  - `determineLiveOperandBits` contains opcode/intrinsic-specific transfer functions.
  - Helpers `determineLiveOperandBitsAdd`, `determineLiveOperandBitsSub`, and internal carry-aware logic for add/sub.
- Dependencies/integration:
  - Uses `AssumptionCache`, `DominatorTree`, `computeKnownBits`, and IR pattern matching.
  - Exposed as `DemandedBitsAnalysis` plus printer pass.
- Important behavior/configuration:
  - Roots are terminators, EH pads, and side-effecting instructions; non-integer roots mark all integer operands live.
  - Special handling exists for shifts, add/sub with known bits, bit ops, casts, select/vector element ops, and several intrinsics (`ctlz`, `cttz`, `fshl/fshr`, min/max, `bswap`, `bitreverse`).
  - Unsupported opcodes default to conservative behavior.
- Risks/study notes:
  - Analysis is scalar-bitwidth based even for int vectors; it tracks per-lane shape only coarsely.
  - If an output is known entirely dead, operand uses may be marked dead even without explicit `DeadUses` entries.
  - Precision depends on `computeKnownBits`; when that is weak, demanded masks stay broad.

## `sources/llvm-project/llvm/lib/Analysis/DependenceAnalysis.cpp`
- Purpose: main memory dependence analyzer for loads/stores, implementing ZIV/SIV/RDIV/MIV tests with SCEV-based reasoning and optional delinearization.
- Key symbols/configuration:
  - CLI knobs: `-da-delinearize`, `-da-disable-delinearization-checks`, `-da-miv-max-level-threshold`, `-da-enable-dependence-test=...`.
  - Core classes: `DependenceInfo`, `Dependence`, `FullDependence`.
  - Test routines: `testZIV`, `strongSIVtest`, `weakCrossingSIVtest`, `weakZero*`, `exactSIVtest`, `exactRDIVtest`, `gcdMIVtest`, `banerjeeMIVtest`.
  - `OverflowSafeSignedAPInt` is a local utility for signed-overflow-safe APInt arithmetic.
- Dependencies/integration:
  - Consumes `AAResults`, `ScalarEvolution`, `LoopInfo`, delinearization helpers, and value-tracking.
  - Supports both new PM analysis and legacy wrapper pass; printer pass dumps pairwise dependences.
- Important behavior:
  - Early exits to “confused”/conservative dependence when aliasing, size precision, pointer bases, loop invariance, or arithmetic properties are insufficient.
  - Can add runtime SCEV predicates when `UnderRuntimeAssumptions` is allowed.
  - Supports “SameSD” loop matching for equal-depth/equal-trip-count sibling loops, but only keeps it for ZIV/SIV/RDIV cases.
  - Delinearization can split one linearized access into multiple subscript pairs, then rerun simpler dependence tests.
- Risks/study notes:
  - Banerjee MIV is disabled by default due acknowledged correctness issues.
  - Many tests require `nsw`/affine addrecs; otherwise subscripts become nonlinear or confused.
  - `depends()` only handles unordered loads/stores; calls, atomics, volatiles, mixed sizes, or imprecise aliasing fall back conservatively.
  - Direction normalization reverses edges/results when leftmost non-`=` direction is `>`.

## `sources/llvm-project/llvm/lib/Analysis/DependenceGraphBuilder.cpp`
- Purpose: shared template implementation for building dependence graphs such as DDG/PDG from instruction regions.
- Key symbols:
  - `AbstractDependenceGraphBuilder<G>` stages: `computeInstructionOrdinals`, `createFineGrainedNodes`, `createDefUseEdges`, `createMemoryDependencyEdges`, `simplify`, `createPiBlocks`, `createAndConnectRootNode`, `sortNodesTopologically`.
  - Uses node/edge ordinals to preserve program order during restructuring.
- Dependencies/integration:
  - Templated over graph type; explicitly instantiated for `DataDependenceGraph` and `DependenceGraphInfo<DDGNode>`.
  - Uses `DependenceInfo::depends()` to create memory edges and SCC traversal to form pi-blocks.
- Important behavior:
  - Def-use edges deduplicate per source node/target node.
  - Memory edges reverse direction when dependence vectors prove `>` at first ordered level; confused dependences create edges both ways.
  - Pi-block creation collapses SCCs, reconnecting incoming/outgoing edges while avoiding redundant duplicates per edge kind.
  - Simplification merges linear def-use chains when structurally safe and acyclic.
- Risks/study notes:
  - Root-node edge minimization is heuristic, not minimal.
  - Simplification only considers single outgoing def-use edges and skips immediate cycles.
  - Graph correctness depends on the underlying dependence analyzer’s conservative/confused results.

## `sources/llvm-project/llvm/lib/Analysis/DevelopmentModeInlineAdvisor.cpp`
- Purpose: TFLite-backed “development mode” ML inline advisor for logging training data and optionally running a model-under-training.
- Key symbols/configuration:
  - Compiled only under `LLVM_HAVE_TFLITE`.
  - CLI opts: `-training-log`, `-ml-inliner-model-under-training`, `-ml-inliner-output-spec-override`, `-ml-inliner-trained-model-feed-prefix`.
  - `TrainingLogger` records features, optional extra model outputs, default decision, advised decision, and outcome.
  - `DevelopmentModeMLInlineAdvisor` switches between logging-only, inference+logging, and inference-only modes.
  - `LoggingMLInlineAdvice` hooks all outcome-reporting paths to emit one `InlineEvent`.
- Dependencies/integration:
  - Extends `MLInlineAdvisor`; uses `ModelUnderTrainingRunner`, `NoInferenceModelRunner`, `Logger`, `TensorSpec`, and training-only TF features.
  - Factory entrypoint is `getDevelopmentModeAdvisor`.
- Important behavior:
  - Input feature names are rewritten with a configurable feed prefix and augmented with training-only tensors.
  - Mandatory advice is always “inline” but is excluded from logging payloads.
  - If no model path is provided, the advisor uses `NoInferenceModelRunner` and logs default-policy decisions.
- Risks/study notes:
  - Entire implementation disappears when TFLite is unavailable.
  - The code asserts either inference or logging exists; “do nothing” mode is not allowed.
  - Output-spec contract is external JSON-driven and brittle if mismatched with the model.

## `sources/llvm-project/llvm/lib/Analysis/DomConditionCache.cpp`
- Purpose: caches which branch conditions affect which values.
- Key symbols:
  - `findAffectedValues` wraps `findValuesAffectedByCondition`.
  - `DomConditionCache::registerBranch` maps each affected `Value*` to the `CondBrInst*`s whose condition constrains it.
- Dependencies/integration:
  - Depends on `ValueTracking`’s condition-analysis helper.
  - Very small utility layer likely used by domination/path-sensitive analyses.
- Risks/study notes:
  - Only conditional branches are handled here; no assumes/switches in this file.
  - Duplicate branch entries per value are suppressed with a linear containment check.

## `sources/llvm-project/llvm/lib/Analysis/DomPrinter.cpp`
- Purpose: legacy DOT printer/viewer pass definitions for dominator and post-dominator trees.
- Key symbols:
  - `DominatorTree::viewGraph` convenience methods.
  - Wrapper pass types for view/print and “only” variants for dom/postdom trees.
  - Factory functions like `createDomPrinterWrapperPassPass()`.
- Dependencies/integration:
  - Uses `DOTGraphTraitsViewerWrapperPass` / `DOTGraphTraitsPrinterWrapperPass`, `DominatorTreeWrapperPass`, `PostDominatorTreeWrapperPass`.
  - Registers passes with `INITIALIZE_PASS`.
- Important behavior:
  - “Only” variants omit function-body details in graph output.
  - `viewGraph` functionality is compiled out in release builds (`NDEBUG`).
- Risks/study notes:
  - Entire file is legacy-pass plumbing; no new PM implementation here.
  - Debug-only graph viewing means diagnostics differ by build configuration.

## `sources/llvm-project/llvm/lib/Analysis/DomTreeUpdater.cpp`
- Purpose: explicit instantiation and `DomTreeUpdater` logic for incrementally maintaining dominator/postdominator trees while CFG blocks are deleted.
- Key symbols:
  - Template instantiations for `GenericDomTreeUpdater<DomTreeUpdater, DominatorTree, PostDominatorTree>`.
  - `deleteBB`, `callbackDeleteBB`, `forceFlushDeletedBB`, `validateDeleteBB`, `dump`.
- Dependencies/integration:
  - Built on `GenericDomTreeUpdaterImpl`, `PostDominators`, IR block/instruction manipulation.
  - Supports eager vs lazy update strategies.
- Important behavior:
  - Lazy deletion defers physical block removal until flush; eager deletion removes immediately.
  - `validateDeleteBB` requires no predecessors, RAUWs all live uses with poison, erases instructions, and inserts `unreachable` to keep IR valid.
  - Callback deletion supports custom deletion ownership after unlinking from parent.
- Risks/study notes:
  - Deferred blocks must remain untouched except for the synthetic `unreachable`; assertions enforce this.
  - Replacing all remaining uses with poison is intentionally destructive and assumes block is unreachable/dead.

## `sources/llvm-project/llvm/lib/Analysis/DominanceFrontier.cpp`
- Purpose: dominance-frontier analysis implementation plus legacy/new PM wrappers and printer.
- Key symbols:
  - Explicit instantiations of `DominanceFrontierBase<BasicBlock, false/true>`.
  - `DominanceFrontierWrapperPass` legacy pass.
  - `DominanceFrontierAnalysis` and `DominanceFrontierPrinterPass` for new PM.
- Dependencies/integration:
  - Requires `DominatorTree`/`DominatorTreeWrapperPass`.
  - Uses `DominanceFrontierImpl.h` for core algorithm.
- Important behavior:
  - `invalidate` treats preservation of the analysis itself, all function analyses, or `CFGAnalyses` as sufficient to keep results.
  - Legacy wrapper recomputes with `DF.analyze(...)` and preserves all.
- Risks/study notes:
  - This file is mainly pass glue; the real frontier computation is delegated to the impl/header base.

## `sources/llvm-project/llvm/lib/Analysis/EphemeralValuesCache.cpp`
- Purpose: lazy cache of “ephemeral” values in a function.
- Key symbols:
  - `EphemeralValuesCache::collectEphemeralValues` calls `CodeMetrics::collectEphemeralValues`.
  - `EphemeralValuesAnalysis::run` constructs the cache from `AssumptionAnalysis`.
- Dependencies/integration:
  - Tied to `AssumptionCache` and `CodeMetrics`.
  - New PM analysis only in this file.
- Risks/study notes:
  - The interesting classification logic lives in `CodeMetrics`; this file is just storage/wiring.
  - `Collected` gates lazy population behavior.

## `sources/llvm-project/llvm/lib/Analysis/FloatingPointPredicateUtils.cpp`
- Purpose: function-specific specializations for floating-point predicate utility hooks.
- Key symbols:
  - `queryDenormalMode(const Function&, Value*)`
  - `lookThroughFAbs(const Function&, Value*, Value*&)`
  - `matchConstantFloat(const Function&, Value*)`
- Dependencies/integration:
  - Uses `PatternMatch` helpers and function-level denormal-mode queries.
  - Specialized template methods likely back a generic predicate simplification framework.
- Important behavior:
  - Denormal mode is selected from the scalar floating semantics of the queried value type.
  - Constant matching accepts poison via `m_APFloatAllowPoison`.
  - `lookThroughFAbs` peels one `fabs` layer.
- Risks/study notes:
  - Extremely narrow file: only template specializations, no broader control flow.
  - Semantics are function-sensitive, not module/global-sensitive.

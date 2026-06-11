## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp`

**Purpose**

This chunk implements core SLP vectorizer mechanics: block-local scheduling, store-chain vectorization, horizontal reduction recognition/emission, build-vector/build-aggregate recognition, and the main `SLPVectorizerPass` driver. The code is heavily cost-gated through `TargetTransformInfo` and guarded by dependency analysis to avoid illegal instruction reordering.

**Important Symbols And Configuration**

- `BoUpSLP::BlockScheduling`
  - `tryScheduleBundle`, `buildBundle`, `extendSchedulingRegion`, `initScheduleData`, `calculateDependencies`, `resetSchedule`
  - Models scalar/vector bundle scheduling inside one basic block.
  - Tracks `ScheduleData`, `ScheduleCopyableData`, `ScheduleBundle`, memory dependencies, control dependencies, copyable elements, expanded binops, and ready lists.
- `BoUpSLP::scheduleBlock`
  - Performs final instruction movement after pre-scheduling validates dependency order.
- `BoUpSLP::getVectorElementSize`
  - Infers element width from stores, inserts, loads, extracts, and scalar expression trees.
- `BoUpSLP::collectValuesToDemote` / `computeMinimumValueSizes`
  - Determines whether integer trees can be safely narrowed using demanded bits, sign bits, known bits, and target costs.
- `SLPVectorizerPass::run` / `runImpl`
  - New pass-manager entry point.
  - Pulls `ScalarEvolution`, `TargetTransformInfo`, `TargetLibraryInfo`, `AAResults`, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `DemandedBits`, and `OptimizationRemarkEmitter`.
  - Skips vectorization if `RunSLPVectorization` is false, no vector registers exist, or the function has `NoImplicitFloat`.
- Store vectorization:
  - `vectorizeStoreChain`
  - `StoreChainContext`
  - `RelatedStoreInsts`
  - `vectorizeStores`
  - `collectSeedInstructions`
- List/vector-build vectorization:
  - `tryToVectorizeList`
  - `findBuildAggregate`, `findBuildAggregateRec`, `getAggregateSize`
  - `vectorizeInsertValueInst`, `vectorizeInsertElementInst`
- Horizontal reductions:
  - `HorizontalReduction`
  - `getRdxKind`
  - `matchAssociativeReduction`
  - `matchOrderedReduction`
  - `tryToReduce`
  - `tryToReduceOrdered`
  - `emitReduction`
  - `getReductionCost`
- Visible tuning/configuration:
  - `SLPCostThreshold`
  - `VectorizeNonPowerOf2`
  - `ShouldVectorizeHor`
  - `EnableStridedStores`
  - `MaxProfitableStride`
  - `MinProfitableStridedStores`
  - `SLPReVec`
  - `RecursionMaxDepth`
  - `ScheduleRegionSizeLimit`
  - `MaxMemDepDistance`
  - `AliasedCheckLimit`
  - `UsesLimit`

**Dependencies**

This code depends on LLVM IR classes and utilities: `Instruction`, `StoreInst`, `LoadInst`, `PHINode`, `InsertElementInst`, `InsertValueInst`, `ShuffleVectorInst`, `IntrinsicInst`, `FixedVectorType`, `DataLayout`, `IRBuilder`, `PatternMatch`, `KnownBits`, `APInt`, `MemoryLocation`, and dominance/loop/alias analyses.

Target integration is central: profitability and legality are queried through `TargetTransformInfo`, `TargetLibraryInfo`, register counts, vector-part counts, intrinsic costs, reduction costs, cast costs, shuffle costs, and store minimum VF.

**Integration Role**

The chunk sits on the hot path of LLVM’s SLP pass. `runImpl` scans basic blocks in post-order, collects store and GEP seeds, vectorizes store chains and reductions, then optimizes gather/shuffle/extract sequences after successful changes.

Scheduling is the correctness layer between tree construction and IR mutation. Before vectorizing a tree, bundles are checked for def-use, memory, control, copyable-element, and expanded-binop dependencies. Final scheduling then physically moves instructions while preserving the validated order.

Store vectorization builds related store groups by pointer distance, forms stride-aware contexts, probes candidate vectorization factors, and records failed/non-schedulable attempts to limit compile time.

Horizontal reduction support recognizes arithmetic, logical, min/max, FP min/max, and ordered `fadd` patterns, then vectorizes profitable subtrees and emits scalar or vector reductions as appropriate.

**Risks And Edge Cases**

- Scheduling has many conservative `std::nullopt` exits around copyable elements, PHI parents, split vectorization, expanded binops, and reused values. These guard known dependency-accounting hazards.
- Memory dependency modeling intentionally uses limits (`AliasedCheckLimit`, `MaxMemDepDistance`) to cap compile-time cost, which can force conservative dependencies.
- Poison semantics are explicitly handled for boolean logical reductions using `freeze`; missed cases here would be correctness-sensitive.
- Ordered reductions are narrower in scope: visible support is focused on ordered `FAdd`.
- Demotion/narrowing relies on demanded bits, sign bits, and known-nonnegative analysis; wrong assumptions could miscompile integer narrowing.
- Non-power-of-2 vectorization is conditionally allowed and must pass target legality/profitability checks.
- Store-chain probing includes compile-time controls (`MaxAttempts`, cached range sizes, non-schedulable VF ranges) because repeated tree building can be expensive.
- Aggregate recognition only accepts homogeneous aggregate shapes and bails out on unclear indexing or deleted insert instructions.

**Study Notes**

Read this chunk as three connected subsystems:

1. Scheduling correctness: `tryScheduleBundle`, `calculateDependencies`, and `scheduleBlock`.
2. Profitability and seed discovery: `vectorizeStoreChain`, `tryToVectorizeList`, `collectSeedInstructions`.
3. Reduction recognition/emission: `HorizontalReduction` and `vectorizeHorReduction`.

The most important invariant is that vectorization only proceeds after the scheduler proves a dependency-safe ordering and cost modeling proves the vector form beats scalar code by `SLPCostThreshold`.

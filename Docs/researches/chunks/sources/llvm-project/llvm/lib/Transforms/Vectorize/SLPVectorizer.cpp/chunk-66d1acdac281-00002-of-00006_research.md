## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp` Chunk 2/6

This chunk covers major internals of LLVM’s bottom-up SLP vectorizer, especially tree ordering, load/store vectorization legality, shuffle/reuse handling, gathered-load recovery, and instruction compatibility analysis.

**Purpose**

The visible code manages how scalar instruction bundles become SLP vector tree entries and how those entries are reordered, costed, and classified as vectorizable, gathered, strided, compressed, scatter/gather, or split-vectorized. It also defines graph/DOT traits for visualizing `BoUpSLP`, scheduling-region state, and cleanup of deleted scalar instructions.

**Important Symbols And Configuration**

- `BoUpSLP::BlockScheduling` state tracks per-basic-block scheduling metadata:
  `ScheduleDataMap`, `ScheduledBundles`, `ReadyInsts`, `ScheduleStart`, `ScheduleEnd`, memory-dependence markers, `SchedulingRegionID`, and copyable-element maps.
- `BoUpSLP::TreeEntry` ordering fields are central:
  `Scalars`, `ReorderIndices`, `ReuseShuffleIndices`, `State`, `UserTreeIndex`, `CombinedEntriesWithIndices`.
- `LoadsState` outcomes used here:
  `Vectorize`, `Gather`, `ScatterVectorize`, `StridedVectorize`, `CompressVectorize`.
- Cost/config knobs referenced include:
  `ScheduleRegionSizeBudget`, `SLPReVec`, `SLPCostThreshold`, `DisableTreeReorder`, `MinProfitableStridedLoads`, `MinProfitableStridedStores`, `MaxProfitableStride`, `MaxProfitableUnorderedLoads`, `VectorizeNonPowerOf2`, `SplitAlternateInstructions`, `EnableStridedStores`, `VectorizeCopyableElements`, `MaxPHINumOperands`, `UsesLimit`.
- Analysis dependencies stored on `BoUpSLP`:
  `ScalarEvolution`, `TargetTransformInfo`, `TargetLibraryInfo`, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `DemandedBits`, `DataLayout`, `OptimizationRemarkEmitter`.

**Core Implementation Areas**

- Graph support:
  `GraphTraits<BoUpSLP *>` and `DOTGraphTraits<BoUpSLP *>` expose the SLP tree for graph traversal and DOT rendering, coloring gather nodes red and scatter/strided/compress nodes blue.

- Cleanup:
  `BoUpSLP::~BoUpSLP()` reinserts temporarily detached instructions if needed, drops references, erases deleted instructions, recursively removes dead scalar producers, and under expensive checks verifies the function.

- Reordering helpers:
  `reorderReuses`, `reorderOrder`, `combineOrders`, `isReverseOrder`, `reorderNodeWithReuses`, `TreeEntry::reorderSplitNode`.
  These maintain scalar order, reuse shuffle masks, split-node order, and poison-aware partial orders.

- Gather/load order discovery:
  `findReusedOrderedScalars`, `findPartiallyOrderedLoads`, and `clusterSortPtrAccesses` try to find profitable orders for gather nodes, extract patterns, and partially consecutive load clusters.

- Pointer and memory analysis:
  `arePointersCompatible`, `calculateRtStride`, `buildCompressMask`, `isMaskedLoadCompress`, `isStridedLoad`, `analyzeConstantStrideCandidate`, `analyzeRtStrideCandidate`, and `canVectorizeLoads`.
  These determine whether loads can become normal vector loads, masked loads plus compress shuffles, interleaved loads, strided loads, or masked gathers.

- Cost wrappers:
  `getShuffleCost`, `getScalarizationOverhead`, `getVectorInstrCost`, `getExtractWithExtendCost`, and `getVectorCallCosts`.
  These add SLP/ReVec-specific behavior, especially when a “scalar” lane is itself a fixed vector and should use subvector insert/extract shuffles.

- Vector construction helpers:
  `createInsertVector` and `createExtractVector` build shuffle-based subvector insert/extract operations.

- Tree reordering passes:
  `reorderTopToBottom()` gathers preferred orders from vectorized loads/stores/extracts/PHIs/gathers/external store users and applies the dominant order by vector factor.
  `reorderBottomToTop()` propagates operand order upward when doing so can reduce shuffles and improve operand matching.

- External uses:
  `buildExternalUses()` records scalar values that must be extracted from the vectorized tree because of non-vectorized users, ignored users, extra debug/external values, or many uses.
  `collectUserStores`, `canFormVector`, and `findExternalStoreUsersReorderIndices` look for external store users that can form vector stores and feed that order back into tree ordering.

- Gathered load recovery:
  `gatherPossiblyVectorizableLoads()` clusters scalar loads by parent/type/underlying object and offsets.
  `tryToVectorizeGatheredLoads()` attempts to vectorize delayed gathered loads, including masked gather, consecutive load ranges, interleaved patterns, and postponed load entries.

- Instruction classification:
  `BoUpSLP::getScalarsVectorizationState()` decides whether a scalar bundle can be vectorized based on opcode-specific legality:
  PHI, extract, insert, load, casts, compares, select/arithmetic/logical ops, GEP, store, call, shuffle-vector.
  It rejects unsafe FP vectorization, non-simple loads/stores, padded scalar types, mismatched call targets/bundles, incompatible GEPs, and unsupported shuffles.

- Operand modeling:
  `PHIHandler` aligns PHI operands by incoming block, using dominance reachability and poison for unreachable blocks.
  `InstructionsCompatibilityAnalysis` builds `InstructionsState`, detects copyable elements, selects main opcodes, normalizes commutative operands, and builds per-lane operand vectors for recursive tree construction.

**Dependencies**

This code depends heavily on LLVM IR and analysis APIs:

- IR classes: `Instruction`, `LoadInst`, `StoreInst`, `PHINode`, `CallInst`, `GetElementPtrInst`, `InsertElementInst`, `ExtractElementInst`, `ShuffleVectorInst`, `CmpInst`, `PoisonValue`, `UndefValue`.
- Analysis/costing: `TargetTransformInfo`, `TargetLibraryInfo`, `ScalarEvolution`, `DominatorTree`, `LoopInfo`, `AssumptionCache`, `DataLayout`.
- Support containers/utilities: `SmallVector`, `SmallDenseMap`, `SmallPtrSet`, `SetVector`, `MapVector`, `PriorityQueue`, `APInt`, `InstructionCost`, `SCEV`.
- Vectorization library hooks: `VFDatabase`, `VFShape`, vector intrinsic helpers, masked gather/load/store legality, interleaved and strided load/store legality.

**Integration Role**

This chunk sits in the middle of SLP tree construction and profitability analysis. It decides what shape a vectorized tree should take before code generation: direct vector ops, gathered scalars, masked gather/scatter, compress-load, strided load/store, split alternate-op nodes, or reordered nodes. Later vector emission and scheduling depend on the state, order, masks, and external-use records built here.

**Risks And Edge Cases**

- Ordering code is mask-heavy and poison-aware; incorrect `ReorderIndices` or `ReuseShuffleIndices` handling can silently create wrong lane mappings.
- Pointer-difference logic relies on `ScalarEvolution`, `getPointersDiff`, and underlying object identity; conservative failure is common, but optimistic success must preserve memory semantics.
- Load/store vectorization explicitly rejects padded scalar types because packed vector memory layout can differ from scalar layout.
- Masked gather/compress/strided decisions are cost-model-sensitive and target-dependent; regressions can appear on targets with unusual shuffle or memory intrinsic costs.
- PHI handling must respect unreachable blocks and incoming-block order.
- Copyable-element modeling uses idempotent operands and opcode compatibility; this is powerful but risks changing semantics for non-commutative or exceptional operations, which the code guards against in several places.
- Reordering can increase shuffles if propagated too far; both top-down and bottom-up passes contain profitability and compile-time guards.
- The destructor mutates IR during cleanup; deleted instruction handling assumes uses have been correctly removed.

**Study Notes**

Read this chunk as the legality/profitability core for SLP tree shape decisions. The most important flow is:

1. `buildTree()` calls recursive tree construction.
2. `getScalarsVectorizationLegality()` builds an `InstructionsState`.
3. `getScalarsVectorizationState()` classifies the bundle.
4. For loads/stores, `canVectorizeLoads()` and stride/compress/gather helpers determine memory strategy.
5. Reordering passes adjust lane order to reduce shuffles and expose vector loads/stores.
6. External uses are collected so scalar users can receive extracts after vectorization.

For debugging lane bugs, focus on `reorderOrder`, `reorderReuses`, `reorderTopToBottom`, `reorderBottomToTop`, and `TreeEntry::reorderSplitNode`. For memory-vectorization behavior, focus on `canVectorizeLoads`, `analyzeConstantStrideCandidate`, `analyzeRtStrideCandidate`, and `isMaskedLoadCompress`.

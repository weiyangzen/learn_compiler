## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp` Chunk `00004/00006`

**Purpose:** This chunk covers a large part of SLP vectorizer cost modeling, tree trimming, gather/shuffle recognition, vector IR emission, external-use extraction, and gather-sequence cleanup. It is centered on `BoUpSLP`, LLVM’s bottom-up SLP vectorization engine.

**Important symbols and behavior:**

- `performExtractsShuffleAction<T>` abstracts multi-step shuffle construction for one or more source vectors plus an optional base vector. It handles undef/poison lanes, vector resizing, identity masks, and two-source shuffle composition.
- `BoUpSLP::calculateTreeCostAndTrimNonProfitable` computes per-entry costs, scales costs by loop iteration context, estimates external extract costs, and trims subtrees when scalar gather reconstruction is cheaper.
- `BoUpSLP::getTreeCost` adds reduction cost, external-use extraction cost, final insertelement reshuffle cost, reduced-bitwidth resize cost, and spill cost. It also decides when keeping original scalar instructions is cheaper than extracting from vectors.
- `tryToGatherSingleRegisterExtractElements` and `tryToGatherExtractElements` detect `extractelement` groups that can be represented as shuffles instead of scalar gathers.
- `isGatherShuffledSingleRegisterEntry` and `isGatherShuffledEntry` detect whether a gather node can reuse existing vectorized tree entries via one- or two-source shuffles.
- `getGatherCost` estimates buildvector/gather cost, accounting for constants, poison/undef sources, scalar insert overhead, and constant-vector shuffles.
- `getLastInstructionInBundle` and `setInsertPointAfterBundle` determine safe insertion points, including special handling for PHIs, gathered loads, split-vectorize entries, copyable elements, unscheduled entries, and dominance ordering.
- `gather` emits buildvector-like IR using `insertelement`, optional root-vector shuffles, integer casts, postponed loop-related inserts, and external-use bookkeeping.
- `ShuffleInstructionBuilder` is the main emission helper for lazy shuffle construction. It tracks up to two input vectors, combines masks, resizes vectors, folds prior shuffles, emits final shuffles, inserts subvectors, and supports delayed gather emission.
- `processBuildVector` builds vector values for gather-like nodes, combining extract shuffles, gather shuffles, constants, splats, reuse masks, subvector insertion, and optional `freeze`.
- `vectorizeTree(TreeEntry *)` emits actual vector IR for many instruction classes: PHI, extract/insert element, casts, compares, select, freeze, arithmetic/binops, loads, stores, GEPs, calls, shuffle/alt-shuffle nodes, and reduced-bitcast forms.
- `vectorizeTree(...)` performs whole-tree emission: schedules blocks, emits special gathered nodes, emits root, resolves postponed gathers, rewrites external scalar users with extracts or reshuffled insertelement chains, queues scalar instructions for deletion, merges debug assignment IDs, and handles reduction cleanup.
- `optimizeGatherSequence` begins cleanup for generated gather/shuffle/extract instructions, including LICM-style hoisting to loop preheaders and CSE worklist ordering by dominator-tree DFS order.

**Dependencies and integration points:**

- Heavily depends on LLVM IR classes: `Value`, `Instruction`, `TreeEntry`, `PHINode`, `LoadInst`, `StoreInst`, `InsertElementInst`, `ExtractElementInst`, `ShuffleVectorInst`, `CmpInst`, `CallInst`.
- Uses LLVM analyses and utilities: `TargetTransformInfo`, `TargetLibraryInfo`, `DominatorTree`, `LoopInfo`, `ScalarEvolution`, `SCEVExpander`, `DataLayout`, pattern matching helpers, `APInt`, `SmallVector`, `SmallDenseMap`, `SmallPtrSet`, `PriorityQueue`.
- Integrates with SLP vectorizer state such as `VectorizableTree`, `ScalarToTreeEntries`, `ValueToGatherNodes`, `DeletedNodes`, `TransformedToGatherNodes`, `ExternalUses`, `MinBWs`, `BlocksSchedules`, `GatherShuffleExtractSeq`, `CSEBlocks`, `PostponedGathers`.
- Emits target-sensitive costs through `TTI` for shuffles, scalarization, extracts, casts, calls, pointer chains, spills, strided memory operations, and vector instruction costs.

**Risks and edge cases visible in this chunk:**

- Cost trimming is delicate: incorrect subtree deletion or gather transformation can produce invalid trees or endless vectorization attempts. Several explicit guards return `InstructionCost::getInvalid()`.
- Poison/undef handling is central. The code distinguishes poison-only undef vectors, undef vectors, frozen splats, non-poison guaranteed values, and less-defined shuffle masks.
- Insertion-point logic is high risk because vectorized values may cross blocks, PHI incoming blocks, EH pads, unreachable blocks, gathered loads, and unscheduled bundles.
- External-use rewriting can clone scalars, reuse existing extracts, emit new extracts, or replace all uses. Incorrect bookkeeping may leave dangling scalar uses or delete needed instructions.
- Reduced bitwidth handling requires careful signedness decisions for casts and external extracts.
- Revectorization (`SLPReVec`) paths support vector-typed “scalars” and require special extract/insert-vector handling.
- The code contains multiple compile-time performance caches, especially around user-list walks, dominance ordering, and `isUsedOutsideBlock`.

**Study notes:**

- Read this chunk as three connected phases: cost/trim decision, vector IR construction, and cleanup/rewrite.
- `TreeEntry` state drives nearly every branch. Important states visible here include `Vectorize`, `NeedToGather`, `SplitVectorize`, `CombinedVectorize`, `CompressVectorize`, `StridedVectorize`, and `ScatterVectorize`.
- Shuffle masks use `PoisonMaskElem` for unused lanes; many transformations depend on preserving or normalizing this convention.
- `ShuffleInstructionBuilder` is the key abstraction to understand before studying vector emission, because many paths defer actual shuffle creation until `finalize`.
- External uses are not simply charged as extracts: the code may keep scalar instructions if cheaper, fold insertelement users into final shuffles, or account for pointer-chain costs when vectorizing GEP-producing roots.
- The load/store handling includes regular contiguous vector loads/stores, compressed loads, masked gathers, and experimental VP strided load/store intrinsics.

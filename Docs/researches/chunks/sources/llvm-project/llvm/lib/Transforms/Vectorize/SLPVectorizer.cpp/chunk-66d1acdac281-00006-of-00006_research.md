## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp`

This chunk implements several late-stage SLP vectorization entry points for a `BasicBlock`, especially cases that are not direct “vectorize this instruction” roots: compares, insert chains, PHIs, stores, GEP index computations, calls, atomics, returns, and operand chains feeding otherwise non-vectorizable roots.

Important symbols and helpers:

- `SLPVectorizerPass::vectorizeCmpInsts` handles compare instructions in three phases: reduction discovery through compare operands, direct operand vectorization via `tryToVectorize`, then grouped compare-list vectorization using `tryToVectorizeSequence`.
- `isNonVectorizableInst` identifies roots whose result cannot be directly vectorized but whose operands may be useful vector seeds. Visible cases include non-trivially-vectorizable calls, atomics, and returns.
- `forEachOperandChainCandidate` abstracts operand selection for calls, `AtomicRMWInst`, `AtomicCmpXchgInst`, stores, and returns.
- `SLPVectorizerPass::vectorizeNonVectorizableInsts` first searches for horizontal reductions feeding these roots, then groups operand instructions by a structural `OperandGroupKey` before attempting vectorization.
- `SLPVectorizerPass::vectorizeInserts` processes `InsertElementInst` / `InsertValueInst` roots in multiple passes: max-VF build-vector matching, horizontal reductions, full build-vector matching, then postponed vectorization.
- `SLPVectorizerPass::vectorizeChainsInBlock` is the main orchestration loop for a block. It vectorizes PHI groups, reductions, postponed inserts/compares/non-vectorizable roots, store operand chains, and FMA retry candidates.
- `SLPVectorizerPass::vectorizeGEPIndices` attempts to vectorize non-constant GEP index computations, filtering constant-difference GEPs using ScalarEvolution.
- `SLPVectorizerPass::vectorizeStoreChains` groups stores by type and compatibility, then vectorizes reversed store chains to respect memory ordering.

Key configuration and feature flags visible here:

- `SLPReVec` allows wider handling of existing vector values in several root filters.
- `NonVectReductions` controls whether operand-chain seeding is allowed for non-reduction contexts and multi-argument calls.
- `ShouldStartVectorizeHorAtStore` affects whether stores trigger horizontal reduction vectorization.
- `ForcePostProcessStoresOperands` and `SLPCostThreshold` gate late store operand-chain vectorization.
- `MaxPHINumOperands` bounds PHI analysis.
- `getMaxVecRegSize`, `getVectorElementSize`, and target cost calls constrain GEP-index and store post-processing profitability.

Dependencies are tightly coupled to LLVM analysis and IR utilities: `DominatorTree` for ordering and reachability, `LoopInfo` for reduction root discovery, `ScalarEvolution` for GEP filtering, `TargetTransformInfo` and `TargetLibraryInfo` for legality/profitability and call classification, `DataLayout` for scalar/vector sizing, and LLVM containers such as `SmallVector`, `SmallSetVector`, `SmallPtrSet`, `SetVector`, and `SmallDenseMap`.

Integration role: this code sits at the block-level SLP discovery layer. It gathers scalar IR patterns into candidate bundles, sorts them into deterministic compatible sequences, and delegates actual tree construction/costing/emission to lower-level routines such as `tryToVectorizeSequence`, `tryToVectorizeList`, `tryToVectorize`, `vectorizeRootInstruction`, `vectorizeStores`, and insert-specific vectorizers.

Risks and sharp edges:

- Iterator invalidation is actively managed by restarting block scans after vectorization deletes instructions.
- Compatibility sorting relies heavily on dominance DFS numbers, instruction opcode, parent block identity, type IDs, scalar size, and program order.
- Store vectorization is conservative around value compatibility, parent blocks, memory order, and compile-time cost.
- Post-process sets must avoid premature vectorization of instructions that are intended to be handled together later.
- The GEP-index path intentionally removes candidates with constant SCEV differences or duplicate indices, which avoids unprofitable bottom-up vectorization but may skip some cases.
- Calls are filtered carefully: inline asm, assume-like intrinsics, memory intrinsics, trivially vectorizable intrinsics, VFDatabase mappings, pointer-heavy argument patterns, and vector-returning calls are treated specially.

Study notes:

- Read `vectorizeChainsInBlock` as the central scheduler: it first handles PHIs, then walks each instruction, collecting roots for delayed processing.
- The repeated pattern is: collect candidates, sort by stable structural properties, check pairwise compatibility, then call `tryToVectorizeSequence`.
- `vectorizeNonVectorizableInsts` is important because it expands SLP beyond normal vector roots by using operands of calls, atomics, returns, and stores as vectorization seeds.
- Store handling appears in two places: regular store-chain vectorization through `vectorizeStoreChains`, and late operand-chain vectorization for stores collected during block traversal.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp`

This chunk covers core mid-pass logic for LLVM’s bottom-up SLP vectorizer: legality filtering, recursive tree construction, tree transformations, shuffle cost modeling, entry cost calculation, tiny-tree rejection heuristics, loop-aware scaling, and spill-cost estimation.

**Purpose**

The visible code decides whether scalar instruction bundles can become vector tree entries, recursively builds `BoUpSLP::VectorizableTree`, transforms profitable special patterns, and computes profitability via `TargetTransformInfo` costs. It handles normal vectorization, gather fallback, split vectorization, strided/scatter/compress load forms, alternate-op shuffles, reductions, and several combined idioms such as FMA, min/max, bitcast reductions, bswap reductions, and compare-bitcast reductions.

**Important symbols and behavior**

- `getScalarsVectorizationLegality(...)` rejects bundles in unreachable/catchswitch blocks, scalable-vector extracts, recursion-depth overflow, duplicated/overlapping tree entries, splats, mixed blocks/opcodes, ephemeral values, unprofitable alternate nodes, and reduction scalars in `UserIgnoreList`.
- `buildTreeRec(...)` is the main recursive builder. It:
  - creates gather nodes for illegal bundles,
  - tries `SplitVectorize` for alternate-op patterns,
  - detects duplicates/reuse shuffles,
  - computes per-instruction vectorization state,
  - validates loop-nest compatibility,
  - schedules bundles through `BlockScheduling`,
  - creates `TreeEntry` nodes by opcode.
- Tree states used heavily here include `Vectorize`, `NeedToGather`, `SplitVectorize`, `CompressVectorize`, `StridedVectorize`, `ScatterVectorize`, and `CombinedVectorize`.
- `canMapToVector(...)` validates aggregate/vector types that can map losslessly to fixed vectors within target register size limits.
- `canReuseExtract(...)` detects extract sequences that can be represented by reusing or shuffling an existing vector/aggregate load.
- `getNumScalarInsts()` and `getNumVectorInsts()` estimate scalar/vector instruction counts while accounting for gathers, external extracts, combined nodes, FMA/minmax fusion, and extract reuse.
- `BaseShuffleAnalysis` and nested `ShuffleCostEstimator` implement mask composition, shuffle look-through, identity detection, build-vector cost estimation, extract-gather cost adjustment, and delayed shuffle cost finalization.
- `transformNodes()` performs graph-level improvements:
  - reorders gather nodes,
  - partially vectorizes gather slices,
  - converts reverse loads/stores to strided operations when cheaper,
  - recognizes interleaved stores,
  - folds select/cmp into min/max or bitcast patterns,
  - folds add/sub + mul into FMA,
  - folds shift/zext/or reductions into bitcast/bswap/load forms,
  - attempts later vectorization of gathered loads.
- `getEntryCost(...)` is the large per-entry cost switch. It computes vector-minus-scalar cost for PHIs, extracts, inserts, casts, compares/selects, arithmetic, GEPs, loads, stores, calls, alternate shuffles, freezes, and combined pseudo-opcodes.
- `isFullyVectorizableTinyTree(...)`, `isTreeTinyAndNotFullyVectorizable(...)`, and `isTreeNotExtendable()` are profitability/early-bail heuristics for small or mostly-gather trees.
- `getScaleToLoopIterations(...)`, `getLoopNestScale(...)`, and `getGatherNodeEffectiveScale(...)` scale costs by loop trip counts, including saturated arithmetic and per-lane gather scaling.
- `getVectorSpillReloadCost(...)` estimates register pressure by target register class and adds spill/reload costs when vector operands/results exceed available registers.
- `getSpillCost()` scans tree live ranges for non-vectorized calls that may force vector values to stay live across calls.

**Dependencies**

This code depends on LLVM analysis and codegen cost APIs:

- CFG/analysis: `DominatorTree`, `LoopInfo`, `ScalarEvolution`, `AssumptionCache`, `DataLayout`.
- Cost modeling: `TargetTransformInfo`, `TargetLibraryInfo`, `InstructionCost`, `IntrinsicCostAttributes`, `MemIntrinsicCostAttributes`.
- IR classes: `Instruction`, `PHINode`, `LoadInst`, `StoreInst`, `CallInst`, `CmpInst`, `SelectInst`, `ShuffleVectorInst`, `ExtractElementInst`, `InsertElementInst`, `GetElementPtrInst`.
- SLP-local structures: `BoUpSLP`, `TreeEntry`, `InstructionsState`, `EdgeInfo`, `ScheduleBundle`, `BlockScheduling`, `InstructionsCompatibilityAnalysis`, `VLOperands`.
- LLVM utilities: `APInt`, `SmallVector`, `SmallDenseMap`, `SmallPtrSet`, `MapVector`, `SetVector`, pattern matching helpers, shuffle mask helpers, and saturating arithmetic helpers.

**Integration role**

This chunk sits in the heart of SLPVectorizer’s profitability pipeline. Earlier discovery code presumably identifies candidate roots; this logic builds a vectorization graph, mutates it into cheaper equivalent forms, and asks target hooks whether replacing scalar code with vector code is profitable. Later code outside the chunk likely uses the resulting `TreeEntry` graph and masks to emit IR.

The visible code is target-sensitive throughout: almost every vectorization decision depends on `TTI`, target register size, legal strided/interleaved access support, intrinsic costs, register pressure, and shuffle costs.

**Risks and edge cases**

- The loop-nest merge logic is subtle. It allows sibling loops only when SCEV proves compatible backedge counts; wrong merging would distort profitability.
- Cost accounting is highly stateful: `MinBWs`, `CombinedOp`, `TransformedToGatherNodes`, `DeletedNodes`, `ExternalUses`, and reuse/reorder masks all affect estimates.
- Shuffle mask composition is complex and sensitive to poison/undef handling, resizing shuffles, REVEC scalar-vector element expansion, and identity/broadcast detection.
- Gather reordering can expose new vectorization but may be reverted if estimated build-vector plus shuffle cost is worse.
- Spill-cost scanning uses bounded CFG walks and memoization; budget exhaustion or incorrect call-free path reasoning could over/underestimate profitability.
- Combined patterns deliberately mark child nodes `CombinedVectorize`; missed or incorrect marking could double-count scalar/vector costs.
- Scalable vectors are explicitly rejected in the extract path shown here.
- Catchswitch blocks are rejected because there is no safe insertion point for required shuffles.
- Several paths rely on assertions about operand entries, masks, fixed vector types, and tree shape; malformed tree state would fail hard in debug builds.

**Study notes**

Read `buildTreeRec()` together with `getEntryCost()`: the former defines what tree states can exist, while the latter defines what each state costs. `transformNodes()` is the bridge between them, changing ordinary tree nodes into cheaper target-aware combined forms.

For shuffle behavior, follow `BaseShuffleAnalysis::createShuffle()` and `ShuffleCostEstimator::finalize()`. They explain why shuffle costs may be delayed and why the apparent tree shape is not always the final cost shape.

For profitability bugs, inspect whether a node is gather/vector/split/combined, whether `ReorderIndices` or `ReuseShuffleIndices` is populated, and whether the target hook being queried matches the intended final IR form.

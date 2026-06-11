## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp`

This chunk implements many `DAGCombiner` rewrites for LLVM SelectionDAG nodes after IR has been lowered into target-aware DAG form. The visible code is optimization-heavy: it folds constants, removes redundant conversions, rewrites FP/math/vector patterns, and performs load/store forwarding, narrowing, slicing, indexing, and merging when target legality and profitability checks allow it.

Important symbols and behaviors:

- Floating-point conversion combines:
  - `foldFPToIntToFP` rewrites `fpto[us]i -> [us]itofp` into `FTRUNC`, optionally preserving clamp semantics with `fmin/fmax`-style nodes.
  - `visitSINT_TO_FP`, `visitUINT_TO_FP`, `visitFP_TO_SINT`, `visitFP_TO_UINT`, `visitFP_ROUND`, `visitFP_EXTEND`, `visitFTRUNC`, `visitFNEG`, `visitFABS`, and `visitFMinMax` handle constants, undef/poison behavior, signed-zero sensitivity, fast-math flags, and target legality.
  - `eliminateFPCastPair` removes widening-after-narrowing FP cast pairs only with `nnan`, `ninf`, and `allowContract`.

- Branch and condition combines:
  - `visitBRCOND` removes redundant `FREEZE`, converts `BRCOND(SETCC)` into `BR_CC` when legal, and invokes `rebuildSetCC`.
  - `rebuildSetCC` recognizes bit-test-like `and/srl` patterns and `xor` conditions that can become `SETCC`.
  - `visitBR_CC` simplifies compare operands through `SimplifySetCC`.

- Indexed load/store transforms:
  - `getCombineLoadStoreParts`, `CombineToPreIndexedLoadStore`, `shouldCombineToPostInc`, `getPostIndexedLoadStoreOp`, and `CombineToPostIndexedLoadStore` convert eligible loads/stores into pre/post-indexed forms.
  - These depend heavily on `TargetLowering` hooks such as `getPreIndexedAddressParts`, `getPostIndexedAddressParts`, and indexed load/store legality.
  - Cycle avoidance uses predecessor searches with bounded worklists.

- Load forwarding and slicing:
  - `ForwardStoreValueToDirectLoad` forwards a uniquely feeding store into a following load when memory type, offset, endian, scalable-vector, legality, and extension/truncation constraints permit.
  - `SliceUpLoad` rewrites one wide integer load used by `trunc` or `trunc(lshr)` chains into smaller loads if legal and profitable.
  - `LoadedSlice` models slice offsets, used bits, load type, alignment, legality, cost, and whether slicing can avoid expensive register-bank copies.

- Store simplification and merging:
  - `ReduceLoadOpStoreWidth` narrows load-op-store sequences involving `and/or/xor` constants.
  - `TransformFPLoadStorePair` can change a floating-point load/store pair into integer load/store operations when the target prefers it.
  - `mergeConsecutiveStores` and helpers merge consecutive stores of constants, extracted vector elements, or loads.
  - `mergeStoresOfConstantsOrVecElts`, `tryStoreMergeOfConstants`, `tryStoreMergeOfExtracts`, and `tryStoreMergeOfLoads` build wider scalar/vector stores while preserving memory flags, AA metadata, alignment, address space, non-temporal state, and dependency safety.
  - `replaceStoreOfFPConstant` rewrites FP constant stores as integer stores for selected FP types.
  - `replaceStoreOfInsertLoad`, `foldToMaskedStore`, `combineStoreConcatTruncVector`, and `splitMergedValStore` target specific store patterns.

- Vector element and build-vector combines:
  - `visitINSERT_VECTOR_ELT` handles out-of-bounds insert as poison, redundant insert/extract pairs, undef/poison inserts, dynamic insert lowering through stack temporaries, shuffle merging, load combining, and build-vector reconstruction.
  - `visitEXTRACT_VECTOR_ELT` folds extracts from `undef`, `insert_vector_elt`, `scalar_to_vector`, `build_vector`, splats, shuffles, bitcasts, concatenations, and vector loads.
  - `refineExtractVectorEltIntoMultipleNarrowExtractVectorElts` attempts to replace wide element extracts plus trunc/shift users with narrower extracts.
  - `reduceBuildVecExtToExtBuildVec`, `reduceBuildVecTruncToBitCast`, `reduceBuildVecToShuffle`, `convertBuildVecExtToExt`, and `convertBuildVecZextToBuildVecWithZeros` canonicalize `BUILD_VECTOR` forms into shuffles, bitcasts, narrower vectors, or vector extends.

Visible configuration and control points include `LegalOperations`, `LegalTypes`, `Level`, `AfterLegalizeDAG`, `AfterLegalizeTypes`, `AfterLegalizeVectorOps`, `OptLevel`, `ForCodeSize`, `StressLoadSlicing`, `EnableStoreMerging`, `EnableReduceLoadOpStoreWidth`, `EnableShrinkLoadReplaceStoreWithStore`, and `ReduceLoadOpStoreWidthForceNarrowingProfitable`. The code also updates counters such as `PreIndexedNodes`, `PostIndexedNodes`, `NodesCombined`, `SlicedLoads`, `OpsNarrowed`, and `LdStFP2Int`.

Key dependencies are LLVM CodeGen DAG abstractions: `SelectionDAG`, `TargetLowering`, `SDNode`, `SDValue`, `LoadSDNode`, `StoreSDNode`, `MaskedLoadSDNode`, `MaskedStoreSDNode`, `AtomicSDNode`, `BaseIndexOffset`, `MachineMemOperand`, `MachinePointerInfo`, `AAMDNodes`, `EVT`, `MVT`, `APInt`, `APFloat`, `KnownBits`, `TypeSize`, and `Align`. Most transforms are gated by target hooks to avoid creating illegal or unprofitable DAG nodes.

Integration role: this file is a central target-aware canonicalization and peephole optimization layer for SelectionDAG. It sits between generic lowering/legalization phases and target instruction selection, improving DAG shape while respecting target legality, memory ordering, aliasing, endian layout, vector legality, and fast-math constraints.

Risks and tricky areas:

- Many transforms are only correct under specific FP flags (`nsz`, `ninf`, `nnan`, `afn`, `allowContract`) or target options such as `NoSignedZerosFPMath`.
- Memory rewrites must preserve volatile/atomic/simple distinctions, address spaces, AA metadata, non-temporal flags, chain ordering, and dependency acyclicity.
- Big-endian and scalable-vector cases are frequently restricted or explicitly bailed out.
- Several combines are phase-sensitive and avoid running before/after legalization to prevent illegal DAGs or legalization cycles.
- Store merging and indexed addressing rewrites rely on bounded graph searches; missed merges and compile-time safeguards are intentional.

Study notes: read this chunk as a collection of conservative local rewrites, not as one algorithm. The repeated pattern is: match a narrow DAG shape, check one-use/cycle/alias constraints, ask `TargetLowering` whether the replacement is legal or profitable, create replacement nodes, then update chains/worklists carefully. The most important mental model is that SelectionDAG values and chains are separate, so any load/store transform must reason about both data value replacement and memory dependency replacement.

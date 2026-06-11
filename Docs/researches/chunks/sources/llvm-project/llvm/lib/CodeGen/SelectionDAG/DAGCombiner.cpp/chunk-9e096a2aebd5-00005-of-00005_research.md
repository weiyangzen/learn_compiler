## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp`

This chunk is a large mid-to-late portion of LLVM SelectionDAG’s combiner logic. It rewrites DAG nodes into simpler, cheaper, or more target-legal forms before and around legalization. The dominant themes here are vector canonicalization, shuffle/concat/extract/insert simplification, select/setcc folding, reciprocal/sqrt estimate expansion, and memory-chain alias cleanup.

Important symbols and routines:

- `DAGCombiner::visitCONCAT_VECTORS`, `visitEXTRACT_SUBVECTOR`, `visitVECTOR_SHUFFLE`, `visitSCALAR_TO_VECTOR`, `visitINSERT_SUBVECTOR`: core vector combine visitors.
- Helpers such as `combineConcatVectorOfScalars`, `combineConcatVectorOfExtracts`, `combineConcatVectorOfCasts`, `foldExtractSubvectorFromShuffleVector`, `combineShuffleOfScalars`, `combineShuffleToAnyExtendVectorInreg`, `combineShuffleToZeroExtendVectorInReg`, `combineTruncationShuffle`, and `combineShuffleOfBitcast` encode many target-aware vector rewrites.
- `DAGCombiner::SimplifyVBinOp` and `SimplifyVCastOp` scalarize or sink vector operations when splats/shuffles make that cheaper.
- `DAGCombiner::SimplifySelect`, `SimplifySelectOps`, `SimplifySelectCC`, `foldSelectCCToShiftAnd`, `foldSelectOfBinops`, and `convertSelectOfFPConstantsToLoadOffset` implement select/setcc-specific combines.
- `BuildSDIV`, `BuildSDIVPow2`, `BuildUDIV`, `BuildSREMPow2`, `BuildLogBase2`, `BuildDivEstimate`, `buildRsqrtEstimate`, and `buildSqrtEstimate` delegate or construct arithmetic expansions.
- `mayAlias`, `GatherAllAliases`, `FindBetterChain`, `parallelizeChainedStores`, and `findBetterNeighborChains` improve memory dependency chains using alias checks.

The code is heavily dependent on SelectionDAG infrastructure: `SelectionDAG`, `SDNode`, `SDValue`, `EVT`, `ShuffleVectorSDNode`, `BuildVectorSDNode`, `LoadSDNode`, `StoreSDNode`, `MachineMemOperand`, `BaseIndexOffset`, `BatchAAResults`, and `TargetLowering`. Almost every transform is guarded by target queries such as `isTypeLegal`, `isOperationLegalOrCustom`, `isShuffleMaskLegal`, `isExtractSubvectorCheap`, `shouldReduceLoadWidth`, and operation availability checks. It also uses LLVM utility types like `SmallVector`, `APInt`, `ArrayRef`, `SmallSetVector`, `std::optional`, and range helpers.

Integration role: these visitors are invoked by the DAG combiner worklist as it sees specific ISD opcodes. Successful combines create replacement DAG nodes through `DAG.getNode`, `DAG.getVectorShuffle`, `DAG.getBuildVector`, `DAG.getLoad`, etc., and often add new nodes back to the worklist. The file ends with `SelectionDAG::Combine(...)`, which constructs `DAGCombiner` and runs it for the requested `CombineLevel`.

Key risks and invariants:

- Many transforms are legalization-phase sensitive: checks against `LegalTypes`, `LegalOperations`, `LegalDAG`, and `Level` avoid creating illegal nodes or combine/legalize loops.
- Vector rewrites must preserve poison/undef semantics. The code frequently distinguishes `UNDEF` from `POISON`, uses `DAG.getFreeze`, and avoids over-defining lanes.
- Fixed-length and scalable vectors are treated differently. Several combines explicitly reject scalable vectors or rely on `getVectorMinNumElements`.
- Endianness matters for bitcast/truncate/extract/load rewrites; several paths are little-endian only.
- Shuffle combines are constrained by mask legality and operand count; many bails prevent forming unsupported target shuffles.
- Memory-chain optimization is conservative around volatile/atomic operations, scalable sizes, missing memory operands, and alias-analysis uncertainty.

Study notes:

- Read vector combines as pattern rewrites with legality/profitability gates, not purely algebraic simplifications.
- The most important mental model is: SelectionDAG combines can create target-specific “better” forms only when later legalization/lowering can handle them.
- For debugging regressions, inspect whether a combine changes undef/poison behavior, creates an illegal type/op after legalization, or loses target-specific shuffle/load lowering opportunities.
- The memory-chain section is separate in flavor: it tries to expose independent stores/loads by walking chain dependencies and proving non-aliasing.

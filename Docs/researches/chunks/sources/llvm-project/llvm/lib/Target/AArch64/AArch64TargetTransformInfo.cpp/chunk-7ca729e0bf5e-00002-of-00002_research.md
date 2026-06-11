## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetTransformInfo.cpp`

Partial view of AArch64 TargetTransformInfo cost/modeling logic. This chunk covers shuffle cost modeling, SVE tail-folding preferences, addressing-mode scaling cost, LSR cost ordering, and CodeGenPrepare operand-sinking profitability for AArch64/NEON/SVE/SME patterns.

**Purpose**
- Models target-specific transformation profitability for AArch64.
- Provides costs for vector shuffles, broadcasts, reverses, splices, subvector insertion, scalable-vector operations, addressing modes, loop strength reduction, and operand sinking.
- Guides LLVM middle-end/vectorizer/CodeGenPrepare decisions so IR transforms align with AArch64 instruction selection opportunities.

**Important symbols and behavior**
- `getShuffleCost(...)` visible tail:
  - Treats broadcast loads as free for code size when foldable into `LD1R`.
  - Uses perfect shuffle tables for fixed 4-lane 16/32-bit vectors.
  - Recognizes native shuffle forms: `ZIP`, `TRN`, `UZP`, `REV`, and non-zero lane splats.
  - Contains `ShuffleTbl` mapping `TTI::ShuffleKind` plus `MVT` to costs for NEON and SVE vector types.
  - Delegates scalable splice to `getSpliceCost`.
  - Models aligned fixed-vector `SK_InsertSubvector` as cheap register moves.
- `containsDecreasingPointers(...)`:
  - Scans loop loads/stores and uses `getPtrStride` through `PredicatedScalarEvolution`.
  - Returns true when any memory access has a negative stride.
- `preferFixedOverScalableIfEqualCost(bool IsEpilogue)`:
  - Honors `SVEPreferFixedOverScalableIfEqualCost` override.
  - Prefers fixed-width epilogue vectorization at equal cost.
  - Otherwise delegates to subtarget policy.
- `preferTailFoldingOverEpilogue(TailFoldingInfo *TFI)`:
  - Requires SVE.
  - Rejects interleaved memory groups.
  - Determines required tail-folding capabilities from reductions, recurrences, and reverse predicates.
  - Uses instruction-count threshold `SVETailFoldInsnThreshold`.
- `getScalingFactorCost(...)`:
  - Builds `TargetLoweringBase::AddrMode`.
  - Returns cost `1` for legal scaled register addressing when scale is neither `0` nor `1`.
  - Returns invalid cost if addressing mode is illegal.
- `shouldTreatInstructionLikeSelect(...)`:
  - Under `EnableOrLikeSelectOpt`, treats certain `or`, `add`, and `sub` instructions like selects.
- `isLSRCostLess(...)`:
  - Under `EnableLSRCostOpt`, compares LSR costs with AArch64-specific priority including register count, instruction count, base adds, recurrence cost, multiplications, scale, immediates, and setup.
- Operand-sinking helpers:
  - `isSplatShuffle`
  - `areExtractShuffleVectors`
  - `areExtractExts`
  - `isOperandOfVmullHighP64`
  - `shouldSinkVectorOfPtrs`
  - `shouldSinkVScale`
  - `isFNeg`
- `AArch64TTIImpl::isProfitableToSinkOperands(...)`:
  - Main profitability hook for sinking operands into the user block.
  - Handles AArch64 NEON/SVE/SME intrinsics, vector reductions, scalar/vector arithmetic, logical ops, gather/scatter pointer vectors, `vscale`, splats, extracts, extends, and FMA/fneg patterns.

**Dependencies visible in chunk**
- LLVM IR classes: `Instruction`, `LoadInst`, `StoreInst`, `ShuffleVectorInst`, `IntrinsicInst`, `GetElementPtrInst`, `InsertElementInst`, `CondBrInst`, `FPMathOperator`, `FixedVectorType`, `ScalableVectorType`, `VectorType`.
- LLVM analysis/lowering infrastructure: `Loop`, `PredicatedScalarEvolution`, `DominatorTree`, `TargetTransformInfo`, `TargetLoweringBase::AddrMode`, `InstructionCost`, `MVT`, `ElementCount`, `StackOffset`.
- Pattern-match utilities: `match`, `m_Shuffle`, `m_ZExtOrSExt`, `m_VScale`, `m_Shl`, `m_Mul`, `m_FNeg`, `m_Not`, `m_InsertElt`, `m_ExtractElt`, etc.
- AArch64-specific subtarget feature checks through `ST`: SVE, SVE2, SME, NEON, full FP16, tail-folding defaults.
- Cost/config flags visible by name: `SVEPreferFixedOverScalableIfEqualCost`, `TailFoldingOptionLoc`, `SVETailFoldInsnThreshold`, `EnableOrLikeSelectOpt`, `EnableLSRCostOpt`.

**Integration role**
- Feeds LLVM vectorizer and scalar optimization profitability decisions through `TargetTransformInfo`.
- Bridges target ISA capabilities with generic IR transforms.
- Helps CodeGenPrepare expose backend-selectable AArch64 patterns such as:
  - `LD1R` broadcast loads
  - `dup`
  - `trn`, `zip`, `uzp`, `rev`, `ext`
  - indexed lane multiply/FMA forms
  - `subl`/`uaddl`-style widened operations
  - `bic`, `orn`, `eon`, `bsl2n`
  - SME tile read/write index folding
  - SVE predicate/test and tail-folding forms

**Risks and edge cases**
- Cost tables are hand-maintained and may become stale as instruction selection or subtarget behavior changes.
- Several heuristics depend on exact IR shapes produced by earlier passes, especially CodeGenPrepare-style vector GEPs, splats, extracts, and extends.
- `areExtractShuffleVectors` rejects scalable types outright, so scalable-vector handling must be covered elsewhere.
- Tail folding avoids interleaved groups and small loops; thresholds and option masks directly affect vectorization strategy.
- Operand sinking can affect register allocation and scheduling; comments explicitly note possible pessimation for scalable-vector `or` with `BSL2N`.
- Some transforms are guarded by feature checks such as `hasFullFP16`, `hasNEON`, `hasSVE2`, `hasSME`; missing or incorrect feature modeling would change legality/profitability.

**Study notes**
- This file is a dense example of target-specific TTI: it does not emit instructions, but strongly shapes which IR forms reach instruction selection.
- The shuffle section is best read alongside AArch64 lowering for `ZIP/TRN/UZP/REV/EXT/TBL`.
- The operand-sinking logic is pattern-driven; small IR shape changes can prevent intended folds.
- SVE policy here balances scalable vectorization, fixed-width fallback, epilogue vectorization, and tail folding rather than always preferring scalable vectors.

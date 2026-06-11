## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/TargetLowering.cpp`

**Purpose:** Implements core `TargetLowering` behavior for LLVM SelectionDAG lowering: libcall creation, tail-call eligibility checks, memory-op lowering choices, demanded-bits/vector-element simplification, `setcc` folding, jump-table relocation defaults, inline asm constraint handling, and default target hook implementations.

**Important symbols and behavior:**
- `TargetLowering::TargetLowering`, destructor, `getTargetNodeName`, `isPositionIndependent`: base construction and simple target defaults.
- `isInTailCallPosition`: validates tail-call position by checking function tail-call disabling, return attributes, and `isUsedByReturnOnly`.
- `parametersInCSRMatch`: checks whether call arguments passed in callee-saved registers match incoming live-ins.
- `TargetLoweringBase::ArgListEntry::setAttributes`: maps LLVM IR call parameter ABI attributes into lowering metadata, including `sret`, `byval`, `inalloca`, `preallocated`, Swift attrs, alignment, and indirect type.
- `makeLibCall`: constructs SelectionDAG call lowering for runtime libcalls, with signed/zero extension decisions and softening metadata.
- `findOptimalMemOpLowering`: chooses legal/safe scalar or vector memory operation types for fixed-size memory lowering, respecting alignment, misalignment support, operation limit, and overlapping access allowance.
- `softenSetCCOperands`: lowers soft-float comparisons into runtime comparison libcalls, including ordered/unordered predicates and two-call combinations.
- Jump-table helpers: `getJumpTableEncoding`, `getPICJumpTableRelocBase`, `getPICJumpTableRelocBaseExpr`, `expandIndirectJTBranch`.
- Demanded-bit optimization:
  - `ShrinkDemandedConstant`
  - `ShrinkDemandedOp`
  - `SimplifyDemandedBits`
  - `SimplifyMultipleUseDemandedBits`
  - `SimplifyDemandedVectorElts`
  - `combineShiftToAVG`
- Target hook defaults:
  - `computeKnownBitsForTargetNode`
  - `computeKnownBitsForTargetInstr`
  - `computeKnownFPClassForTargetInstr`
  - `ComputeNumSignBitsForTargetNode`
  - `SimplifyDemandedBitsForTargetNode`
  - `SimplifyDemandedVectorEltsForTargetNode`
  - undef/poison and NaN target-node hooks.
- Boolean helpers: `isConstTrueVal`, `isConstFalseVal`, `isExtendedTrueVal`.
- `SimplifySetCC` and helpers fold many integer/FP compare patterns, including bit tests, rotate/funnel-shift comparisons, `ctpop`, truncation checks, boolean compares, `and/or` masks, exact rem/div-related cases, and compare canonicalization.
- Inline asm handling:
  - `getConstraintType`
  - `LowerXConstraint`
  - `LowerAsmOperandForConstraint`
  - `getRegForInlineAsmConstraint`
  - `AsmOperandInfo::{isMatchingInputConstraint,getMatchedOperand}`
  - `ParseConstraints`
  - `getMultipleConstraintMatchWeight`
  - `getSingleConstraintMatchWeight`
  - `getConstraintPreferences`
  - `ComputeConstraintToUse`
- Division helpers visible at the end:
  - `BuildExactSDIV`
  - partial `BuildExactUDIV`, ending mid-expression in this chunk.

**Dependencies:** Heavy SelectionDAG/CodeGen integration through `SelectionDAG`, `SDValue`, `SDNode`, `EVT`, `MVT`, `KnownBits`, `DAGCombinerInfo`, `MachineFunction`, `MachineRegisterInfo`, `TargetMachine`, `TargetRegisterInfo`, `RTLIB`, `InlineAsm`, and IR attributes/types. It also depends on target hooks exposed by `TargetLoweringBase`/`TargetLowering`, data layout endianness, legality queries, memory access legality, and libcall mappings.

**Integration role:** This file is a central target-independent lowering and DAG-combine support layer. Targets inherit or override these hooks to customize legality, known-bits reasoning, inline asm lowering, comparison lowering, memory operation expansion, and runtime helper calls. The visible code is used both before and after legalization, with many folds explicitly guarded by `LegalTypes`, `LegalOperations`, `isBeforeLegalize`, or target legality queries.

**Risks and invariants:**
- Many transforms depend on poison/undef preservation, one-use checks, legal operation checks, and exact/nuw/nsw/disjoint flag handling. Several paths explicitly drop flags after simplification.
- Vector handling is conservative for scalable vectors; many cases return early because element counts are unknown.
- Endianness-sensitive bitcast and vector-element logic is mostly little-endian in the visible code, with TODOs for big-endian coverage.
- Inline asm constraint parsing has ABI/user-facing consequences; mismatched tied operands can trigger fatal errors.
- Libcall softening assumes target libcall availability and reports fatal usage/internal errors when missing.
- Some transforms intentionally avoid min-size functions, cheap target operations, opaque constants, or legal immediates to prevent regressions.

**Study notes:**
- Read `SimplifyDemandedBits` as the main optimization engine: it both computes known bits and opportunistically rewrites DAG nodes.
- Track `DemandedBits` versus `DemandedElts`; many vector folds are correct only because unused lanes can become undef.
- Pay attention to `Depth` and `SelectionDAG::MaxRecursionDepth`; recursive reasoning is deliberately bounded.
- `SimplifySetCC` is a dense collection of canonicalization and target-cost-sensitive compare folds; study by pattern family rather than linearly.
- The target hook defaults are conservative. Backend-specific behavior depends on overrides outside this chunk.
- This chunk is partial; `BuildExactUDIV` is incomplete here, so later division-combine behavior cannot be fully summarized from this view alone.

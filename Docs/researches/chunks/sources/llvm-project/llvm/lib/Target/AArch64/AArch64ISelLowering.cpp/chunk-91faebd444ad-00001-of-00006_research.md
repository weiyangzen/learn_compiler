## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp`

This chunk is the start of LLVM’s AArch64 SelectionDAG lowering implementation. It defines much of `AArch64TargetLowering` setup: legal register classes, operation legalization policy, target DAG combines, custom lowering hooks, and several machine pseudo-instruction expansion helpers.

**Purpose and Integration Role**

- Implements AArch64 target lowering for LLVM CodeGen, especially SelectionDAG legalization and lowering from generic `ISD::*` nodes into AArch64-specific DAG nodes, machine pseudos, or libcalls.
- Bridges LLVM IR/legalized DAG semantics to AArch64 architectural features: GPR/FPR calling registers, NEON, SVE, SME, pointer authentication, atomics, strict FP, vector reductions, masked memory ops, and FP environment control.
- The constructor `AArch64TargetLowering::AArch64TargetLowering` is central: it declares what is `Legal`, `Custom`, `Expand`, `Promote`, or `LibCall` for many scalar/vector value types based on `AArch64Subtarget`.

**Important Symbols and Configuration**

- Command-line toggles:
  - `EnableAArch64ELFLocalDynamicTLSGeneration`
  - `EnableOptimizeLogicalImm`
  - `EnableCombineMGatherIntrinsics`
  - `EnableExtToTBL`
  - `MaxXors`
  - `EnableSVEGISel`
  - `UseFEATCPACodegen`
- ABI/calling convention data:
  - `GPRArgRegs`: `X0`-`X7`
  - `FPRArgRegs`: `Q0`-`Q7`
  - exported through `llvm::AArch64::getGPRArgRegs()` and `getFPRArgRegs()`
- Target value-type helpers:
  - `getPackedSVEVectorVT`
  - `getPromotedVTForPredicate`
  - `isPackedVectorType`
  - `isPackedPredicateType`
  - `isUnpackedType`
- Condition/flag type constants:
  - `CondCodeVT = MVT::i32`
  - `FlagsVT = MVT::i32`
- Major class methods visible:
  - `AArch64TargetLowering` constructor
  - `addTypeForNEON`
  - `addTypeForFixedLengthSVE`
  - `getSetCCResultType`
  - `computeKnownBitsForTargetNode`
  - `ComputeNumSignBitsForTargetNode`
  - `allowsMisalignedMemoryAccesses`
  - `EmitInstrWithCustomInserter`
  - many `Lower*` routines for FP/int/vector/SVE/SME operations

**Dependencies**

This file depends heavily on LLVM CodeGen and AArch64 target internals:

- AArch64 target headers: calling convention, subtarget, register info, machine function info, addressing modes, SME attributes, immediate expansion, perfect shuffle.
- LLVM SelectionDAG APIs: `SelectionDAG`, `SDValue`, `SDNode`, `TargetLowering`, `TargetLoweringOpt`.
- Machine code APIs: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`, `BuildMI`.
- IR and analysis utilities: intrinsics, attributes, data layout, value tracking, vector utilities.
- AArch64-specific intrinsic IDs from `IntrinsicsAArch64.h`.

**Key Lowering Areas in This Chunk**

- Register-class setup for:
  - scalar GPRs
  - FP/SIMD registers
  - NEON fixed vectors
  - SVE predicate/data registers
  - SME-related predicate/counter handling
- Legalization policies for:
  - branches, selects, comparisons
  - pointer authentication
  - `f128` libcalls/custom lowering
  - FP rounding/conversion
  - atomics and outlined atomics
  - non-temporal 256-bit loads/stores
  - strict FP
  - fixed-length and scalable vectors
  - SVE/SME masked loads, stores, gathers, scatters, reductions, compress, histogram, loop dependence masks
- Custom inserters expand pseudos such as:
  - `F128CSEL`
  - `PROBED_STACKALLOC_DYN`
  - `CHECK_MATCHING_VL_PSEUDO`
  - SME/ZA/ZT load/store/zero pseudos
  - pointer-authentication `PAC`
- FP environment lowering:
  - `LowerGET_ROUNDING`
  - `LowerSET_ROUNDING`
  - `LowerGET_FPMODE`
  - `LowerSET_FPMODE`
  - `LowerRESET_FPMODE`
- Comparison and condition-code conversion:
  - `changeIntCCToAArch64CC`
  - `changeFPCCToAArch64CC`
  - `emitComparison`
  - CCMP/FCCMP conjunction formation helpers

**Notable Algorithms**

- Logical immediate optimization:
  - `targetShrinkDemandedConstant` and `optimizeLogicalImm` rewrite demanded-bit constants so AArch64 logical-immediate encodings can be used.
- CCMP chain formation:
  - `canEmitConjunction`, `emitConjunctionRec`, and `emitConjunction` recognize trees of `AND`/`OR`/`SETCC` and lower them into conditional compare sequences.
- Vector multiply lowering:
  - detects widening multiply forms for `SMULL`/`UMULL`
  - handles multiply-by-special-constant as shift/add/sub for some vector cases.
- BF16 conversion handling:
  - includes careful rounding/sticky-bit paths for integer-to-`bf16`, and manual BF16 FP rounding when hardware support is unavailable.
- SVE predicate bitcasts:
  - `getSVEPredicateBitCast` preserves inactive-lane correctness by zeroing newly introduced predicate lanes unless known zero by construction.

**Risks and Fragile Areas**

- Feature gating is dense. Many legality decisions depend on subtle combinations of `hasSVE`, `hasSVE2`, `hasSME`, streaming mode, `hasBF16`, `hasFullFP16`, `hasLSE`, `hasLSFE`, `hasLSE128`, and fixed-length SVE preferences.
- Type legality is highly sensitive. Incorrect `Legal`/`Custom`/`Expand` choices can create invalid DAGs, missed combines, or instruction selection failures.
- Predicate and unpacked SVE vector handling is risky because conceptual element layout may not match physical register layout.
- Strict FP paths need chain preservation; several routines distinguish strict and non-strict opcodes.
- Machine pseudo expansion mutates CFG and live-ins, especially `EmitF128CSEL` and `EmitCheckMatchingVL`; mistakes can break PHIs, flags liveness, or verifier invariants.
- Pointer-auth discriminator folding relies on recognizing specific machine instruction shapes such as `MOVKXi` and immediate moves.
- The file contains comments noting current limitations/FIXMEs around TLS relocations, `f128` min/max, strict vector comparisons, SVE GlobalISel fallback, and fixed-length SVE support breadth.

**Study Notes**

- Start with the constructor: it is the policy map for all later lowering behavior.
- Track subtarget predicates before reading any lowering routine; most behavior is conditional on CPU/architecture features.
- Learn the distinction between:
  - generic `ISD::*` nodes
  - AArch64-specific `AArch64ISD::*` nodes
  - final machine opcodes/pseudos in `AArch64::*`
- For SVE code, pay attention to packed vs unpacked vector types and predicate lane zeroing.
- For custom inserters, study CFG edits and operand conventions rather than only emitted opcodes.
- For FP conversion code, check scalar/vector/scalable and strict/non-strict cases separately; they often follow different legality paths.

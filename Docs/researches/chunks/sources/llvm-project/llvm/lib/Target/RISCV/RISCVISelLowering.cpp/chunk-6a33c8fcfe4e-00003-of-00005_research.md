## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp`

Partial chunk of RISC-V SelectionDAG lowering and DAG-combine logic, heavily focused on RVV vector lowering, fixed-length-to-scalable vector adaptation, memory intrinsics, FP environment lowering, custom type legalization, and RISC-V-specific DAG optimizations.

**Purpose**

This code lowers generic LLVM SelectionDAG operations into RISC-V-specific `RISCVISD::*` nodes and RISC-V intrinsics. The visible chunk covers:

- RVV vector interleave/deinterleave/reverse/splice/compress.
- Fixed-length vector load/store lowering through scalable RVV containers.
- Masked, VP, strided, gather, scatter, fault-first loads.
- Floating-point CSR environment operations.
- Custom legalization for RV32/RV64 scalar integer, FP, vector, and intrinsic edge cases.
- DAG combines for arithmetic, bit operations, reductions, vector widening, vendor extensions, and memory-pair formation.

**Important Symbols And Configuration**

Key lowering entry points visible:

- `lowerVECTOR_DEINTERLEAVE`, `lowerVECTOR_INTERLEAVE`
- `lowerSTEP_VECTOR`, `lowerVECTOR_REVERSE`, `lowerVECTOR_SPLICE`
- `lowerFixedLengthVectorLoadToRVV`, `lowerFixedLengthVectorStoreToRVV`
- `lowerMaskedLoad`, `lowerMaskedStore`, `lowerLoadFF`
- `lowerVectorCompress`
- `lowerVectorStrictFSetcc`
- `lowerABS`, `lowerToScalableOp`, `lowerVPOp`
- `lowerVPMergeMask`, `lowerVPSpliceExperimental`, `lowerVPReverseExperimental`
- `lowerVPStridedLoad`, `lowerVPStridedStore`
- `lowerMaskedGather`, `lowerMaskedScatter`
- FP CSR/environment lowering: `lowerGET_ROUNDING`, `lowerSET_ROUNDING`, `lowerGET_FPENV`, `lowerSET_FPENV`, `lowerRESET_FPENV`, `lowerGET_FPMODE`, `lowerSET_FPMODE`, `lowerRESET_FPMODE`
- Custom type legalization: `RISCVTargetLowering::ReplaceNodeResults`

Important helper/combine symbols:

- `widenVectorOpsToi8`
- `getRISCVWOpcode`, `customLegalizeToWOp`, `customLegalizeToWOpWithSExt`
- Reduction combines: `getVecReduceOpcode`, `combineBinOpOfExtractToReduceTree`, `combineBinOpToReduce`
- Scalar arithmetic combines: `transformAddShlImm`, `combineShlAddIAdd`, `transformAddImmMulImm`
- Boolean/select combines: `combineSelectAndUse`, `combineDeMorganOfBoolean`, `combineAddOfBooleanXor`, `combineSubOfBoolean`
- Vector narrowing/widening combines: `combineBinOpOfZExt`, `combineTruncSelectToSMaxUSat`, `combinePExtTruncate`
- RVV widening framework: `NodeExtensionHelper`, `CombineResult`, `combineOp_VLToVWOp_VL`
- Vendor-specific combines: XTHead memory pair, Xqcibm bitfield insert, XRivos Vizip, Zvzip, Zvabd, Zicond-like `CZERO`.

Configuration and feature gates are mostly through `Subtarget`, including:

- Standard/vector extensions: `hasVInstructions`, `hasStdExtZvzip`, `hasStdExtZvabd`, `hasStdExtZvbb`, `hasStdExtZbb`, `hasStdExtZbs`, `hasStdExtZbkb`, `hasStdExtZfh`, `hasStdExtZfhOrZhinx`, `hasStdExtZfbfmin`, `hasStdExtP`, `hasStdExtM`, `hasStdExtZmmul`
- Vendor extensions: `hasVendorXRivosVizip`, `hasVendorXTHeadMemPair`, `hasVendorXTHeadBb`, `hasVendorXqcibm`, `hasVendorXqciac`
- Architecture state: `is64Bit`, `getXLenVT`, `getELen`, `getRealMaxVLen`, `getRealMinVLen`, `getMaxLMULForFixedLengthVectors`, endianness.

**Dependencies**

This code depends on LLVM SelectionDAG infrastructure:

- `SelectionDAG`, `SDValue`, `SDNode`, `SDLoc`, `SDVTList`, `EVT`, `MVT`
- DAG node families: `ISD::*`, `RISCVISD::*`
- VP/masked node types: `VPLoadSDNode`, `VPStoreSDNode`, `MaskedLoadSDNode`, `MaskedStoreSDNode`, `VPGatherSDNode`, `VPScatterSDNode`
- Memory and frame machinery: `MachineFunction`, `MachineMemOperand`, `MachinePointerInfo`, fixed stack objects
- RISC-V target support: `RISCVSubtarget`, `RISCVVType`, `RISCVTargetLowering`, `RISCVSelectionDAGInfo`, `RISCVSysReg`, `RISCVFPRndMode`, `RISCVExceptFlags`
- LLVM utilities: `SmallVector`, `SmallPtrSet`, `APInt`, `KnownBits`, pattern matching via `SDPatternMatch`.

The RVV lowering repeatedly uses target helper routines visible by call but not defined in this chunk, such as `getContainerForFixedLengthVector`, `convertToScalableVector`, `convertFromScalableVector`, `getDefaultVLOps`, `getDefaultScalableVLOps`, `getAllOnesMask`, `computeVLMax`, `lowerScalarInsert`, `getVSlidedown`, and `getVSlideup`.

**Integration Role**

This chunk sits in the backend lowering path between generic LLVM IR/SelectionDAG operations and RISC-V instruction selection. It normalizes high-level vector, VP, masked, FP, and scalar operations into RISC-V-specific DAG nodes or target intrinsics that later instruction selection can match to RVV, scalar ISA, CSR, or vendor-extension instructions.

A central pattern is converting fixed-length vectors into scalable RVV container types, lowering the scalable form, then converting back. This lets fixed-vector IR reuse RVV machinery while preserving fixed-vector semantics.

Memory lowering maps generic and VP memory nodes to RISC-V vector intrinsics such as `riscv_vle`, `riscv_vle_mask`, `riscv_vse`, `riscv_vse_mask`, `riscv_vlse`, `riscv_vsse`, `riscv_vluxei`, and `riscv_vsoxei`. Segment load/store intrinsics implement interleave/deinterleave fallbacks for factors greater than two.

`ReplaceNodeResults` participates in custom type legalization, especially where generic legalization would lose information needed to select RISC-V `*W`, packed, RV32 pair, or special FP conversion instructions.

The DAG-combine functions improve generated code before/after legalization by recognizing RISC-V-specific idioms: widening RVV ops, `shXadd`, `orc.b`, `brev8`, `czero`, vector reductions, bitfield insertion, memory-pair instructions, and VP reverse-to-strided-memory transforms.

**Risks And Edge Cases**

- Fixed-length vector handling is sensitive to container type, `VL`, `VLMAX`, LMUL, and `vscale`. Several paths manually compensate indices or slide values; off-by-one or wrong scaling would miscompile subvector/reverse/splice cases.
- Many transforms are guarded by subtarget feature bits. Incorrect feature predicates could emit unsupported instructions or miss profitable lowering.
- Mask vectors often need widening to `i8` and conversion back through `SETCC`; this is semantically delicate for EVL, passthru, and tail policy.
- Several code paths explicitly rely on `undef`, passthru, `freeze`, one-use checks, or known-zero/sign-bit analysis. These are important for poison/undef correctness and profitability.
- Gather/scatter comments state RVV indexed memory uses unsigned unscaled byte offsets; index truncation/extension must remain consistent with RVV semantics.
- FP strict comparison lowering has special qNaN handling because RVV compare instructions may not raise exceptions in the desired way.
- Some comments mark known limitations, e.g. manual splitting for LMUL=8 index promotion, VLMAX assumptions around `65536`, and deliberately imperfect undef handling in multiply expansion.
- Stack-spill fallback for interleave/deinterleave introduces memory traffic and depends on correct alignment, tuple type sizing, and chain management.
- Custom legalization for RV32/RV64 has many assert-backed assumptions; if earlier legalization changes node shapes, these paths may fail or silently miss optimizations.

**Study Notes**

- Track the fixed-vector pattern first: `getContainerForFixedLengthVector` → `convertToScalableVector` → RVV lowering → `convertFromScalableVector`.
- For RVV memory, compare unmasked and masked intrinsic operand layouts; the masked forms usually add `Mask`, `VL`, and policy operands.
- For VP operations, note that EVL is explicit and sometimes promoted/positioned carefully when mapping to `*_VL` nodes.
- `NodeExtensionHelper` is the main abstraction for widening-combine recognition. It classifies operands as zero/sign/FP/bf16 extensions, splats, or already-widened forms, then materializes `VW*`, `VFW*`, or `VWMULSU` nodes.
- `ReplaceNodeResults` is not ordinary lowering; it is type-legalization repair. Read it with the illegal/legal type transition in mind.
- Many combines are profitability-driven and phase-sensitive, using `DCI.isBeforeLegalize`, `isAfterLegalizeDAG`, one-use checks, and `hasMinSize`.
- Vendor extension paths are intentionally isolated by subtarget checks and usually provide alternate instruction selection opportunities without changing generic semantics.

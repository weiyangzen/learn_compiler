## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelDAGToDAG.cpp`

**Purpose:** Implements the AArch64 SelectionDAG-to-DAG instruction selector. This chunk covers selector class setup, many ComplexPattern helpers, address-mode matching, immediate matching, tuple/register-sequence construction, custom lowering for AArch64 intrinsics, bitfield optimizations, SVE/SME multi-vector handling, pointer authentication selection, system register reads/writes, and the beginning of the main `Select` dispatcher.

**Important symbols and configuration:**
- `AArch64DAGToDAGISel` derives from `SelectionDAGISel`; `runOnMachineFunction` captures `AArch64Subtarget`.
- `AArch64DAGToDAGISelLegacy` wraps the selector for the legacy pass manager via `INITIALIZE_PASS`.
- `DEBUG_TYPE` is `aarch64-isel`; `PASS_NAME` is `AArch64 Instruction Selection`.
- Includes generated matcher code through `#include "AArch64GenDAGISel.inc"`.
- MSVC non-Clang debug builds use `#pragma inline_depth(0)` as a workaround for LLVM issue 114425.

**Key implementation areas:**
- Immediate selection:
  - `SelectArithImmed`, `SelectNegArithImmed` match AArch64 add/sub 12-bit immediates with optional `lsl #12`.
  - `SelectRDVLImm`, `SelectRDSVLShiftImm`, `SelectCntImm`, `SelectEXTImm` select scalable-vector-related multipliers.
  - SVE immediate helpers include `SelectSVEAddSubImm`, `SelectSVEAddSubSSatImm`, `SelectSVECpyDupImm`, `SelectSVELogicalImm`, `SelectSVEArithImm`, `SelectSVEShiftImm`, and `SelectSVESignedArithImm`.
  - NEON splat decoding helpers translate NEON `FMOV`, `MOVI`, `MOVIshift`, `MVNIshift`, `MOVIedit`, and `DUP` forms into SVE logical/add/sub/signed arithmetic immediates.

- Addressing modes:
  - `SelectAddrModeIndexed*`, `SelectAddrModeIndexedBitWidth`, `SelectAddrModeUnscaled`, `SelectAddrModeWRO`, and `SelectAddrModeXRO` select scaled immediate, signed immediate, unscaled, 32-bit register offset, and 64-bit register offset forms.
  - Folding profitability is guarded by `isWorthFoldingAddr`, `isWorthFoldingALU`, `isWorthFoldingSHL`, and `isWorthFoldingADDlow`.
  - Frame indices are converted to target frame indices with pointer type from `TargetLowering` and `DataLayout`.
  - SVE load/store addressing is centralized through `findAddrModeSVELoadStore`.

- Register operand and tuple helpers:
  - `SelectShiftedRegister`, `SelectShiftedRegisterFromAnd`, `SelectArithExtendedRegister`, and `SelectArithUXTXRegister` produce encoded shift/extend operands.
  - `narrowIfNeeded` and `Widen` synthesize subregister operations for AArch64 register-class constraints.
  - `createDTuple`, `createQTuple`, `createZTuple`, `createZMulTuple`, and `createTuple` build `REG_SEQUENCE` nodes for vector-list instructions.

- Intrinsic and custom node selection:
  - `SelectLoad`, `SelectPostLoad`, `SelectLoadLane`, `SelectPostLoadLane`, `SelectStore`, `SelectPostStore`, `SelectStoreLane`, and `SelectPostStoreLane` select NEON structured memory intrinsics.
  - `SelectPredicatedLoad`, `SelectContiguousMultiVectorLoad`, and `SelectPredicatedStore` cover SVE predicated/multi-vector memory forms.
  - `SelectDestructiveMultiIntrinsic`, `SelectUnaryMultiIntrinsic`, `SelectCVTIntrinsic`, `SelectCVTIntrinsicFP8`, `SelectClamp`, `SelectPExtPair`, and `SelectWhilePair` select many SVE/SME tuple-result intrinsics.
  - SME helpers include tile selection, multi-vector moves, `SelectMultiVectorLutiLane`, `SelectMultiVectorLuti`, and tile-slice matching.
  - Pointer authentication is handled by `SelectPtrauthAuth`, `SelectPtrauthResign`, and `extractPtrauthBlendDiscriminators`.
  - Memory tagging `tagp` is selected by `SelectTagP`, with a stack-slot fast path in `trySelectStackSlotTagP`.

- Bitfield and shift optimizations:
  - `tryBitfieldExtractOp`, `tryBitfieldExtractOpFromSExt`, and helpers recognize `AND`, shifts, `SIGN_EXTEND_INREG`, and existing machine bitfield nodes as `UBFM`/`SBFM`.
  - `tryBitfieldInsertOp` and `tryBitfieldInsertInZeroOp` recognize `BFM`, `BFI`, `BFXIL`, and `UBFIZ` opportunities.
  - `getUsefulBits` traces selected machine-node users to avoid preserving bits that are provably unused.
  - `tryShiftAmountMod` removes redundant shift-amount masking or arithmetic when AArch64 variable shifts already modulo the amount.

**Dependencies and integration role:**
- Depends heavily on LLVM CodeGen SelectionDAG APIs: `SDNode`, `SDValue`, `SelectionDAG`, `MachineSDNode`, `MemSDNode`, `LoadSDNode`, `MachineMemOperand`.
- Uses AArch64 target metadata and generated definitions: `AArch64::` opcodes/registers/subregs/regclasses, `AArch64ISD`, `AArch64_AM`, `AArch64SysReg`, `AArch64PState`, `AArch64Subtarget`, `AArch64FunctionInfo`.
- Integrates with TableGen-generated DAG selection through `AArch64GenDAGISel.inc`; this file supplies custom cases that generic/generated matching cannot express or where profitability/subtarget checks are needed.
- The main `Select` dispatcher handles special nodes before falling back to generated selection via `SelectCode(Node)` later in the file, not visible in this chunk.

**Risks and edge cases:**
- Many transforms depend on exact constant ranges, one-use checks, known-bits analysis, and subtarget feature flags; incorrect matching can change flags, memory addressing legality, or register allocation constraints.
- Address-mode folding deliberately avoids some reusable expressions to prevent duplicating computations or increasing micro-ops on specific subtargets.
- Bitfield transforms are subtle: comments mention DAGCombine/simplify-demanded-bits altering masks, so helpers compensate with ignored-bit accounting.
- Some intrinsic selections return even when an opcode lookup fails, relying on “do nothing” behavior after optional `SelectOpcodeFromVT`; this is intentional-looking but easy to misread.
- Endianness affects vector indexed loads and ptrauth/system-register pair extraction behavior.
- System register selection must respect feature availability and readable/writeable flags; otherwise it falls back or refuses selection.

**Study notes:**
- Read this file as the handwritten companion to AArch64 TableGen instruction selection.
- The most reusable patterns are: match DAG shape, check legality/profitability, build target constants/register-class nodes, call `SelectNodeTo` or construct a machine node, transfer memory operands when needed, then replace uses/remove the old node.
- For AArch64 addressing, separate scaled immediate, unscaled immediate, reg+W extend, and reg+X offset forms; the helper names encode those choices.
- For SVE/SME, pay attention to tuple construction and subregister extraction. Many intrinsics return multiple vectors through one untyped tuple-like machine result.
- This chunk ends mid-way through `ISD::INTRINSIC_VOID` store handling, so later store cases, fallback selection, and `PreprocessISelDAG` are not visible here.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp`

This chunk implements a large part of AArch64 SelectionDAG lowering: ABI-specific lowering, inline assembly constraint handling, NEON/SVE vector lowering, memory intrinsic metadata, interleaved load/store lowering, stack allocation probing, and target cost/legalization hooks.

**Purpose**

The code converts target-independent DAG/IR operations into AArch64-specific DAG nodes, intrinsics, or legality decisions. It is especially focused on:

- Address materialization for constant pools and block addresses.
- Varargs lowering for Darwin, Windows/Arm64EC, and AAPCS.
- Return/frame address builtins and pointer authentication cleanup.
- Inline assembly register/immediate/flag constraints.
- NEON and SVE vector shuffles, build vectors, splats, extracts/inserts, reductions, shifts, divs, and constants.
- Memory operation type selection and interleaved load/store intrinsic formation.
- Target legality/profitability hooks used by DAG combine, IR transforms, and instruction selection.

**Important Symbols And Configuration**

- `LowerConstantPool`, `LowerBlockAddress`: choose `getAddr`, `getAddrTiny`, `getAddrLarge`, or GOT/PAC-aware forms depending on code model, PIC, Mach-O, and pointer-auth settings.
- `LowerDarwin_VASTART`, `LowerWin64_VASTART`, `LowerAAPCS_VASTART`, `LowerVACOPY`, `LowerVAARG`: encode platform-specific `va_list` layout and vararg state initialization.
- `LowerRETURNADDR`, `LowerFRAMEADDR`, `LowerADDROFRETURNADDR`: expose frame/return address with frame-info side effects and PAC stripping via `XPACI`/`XPACLRI`.
- Inline asm helpers:
  - `getConstraintType`
  - `getSingleConstraintMatchWeight`
  - `getRegForInlineAsmConstraint`
  - `LowerAsmOperandForConstraint`
  - `LowerAsmOutputForConstraint`
  - SVE/SME-specific parsing for `{zN}`, `{pN}`, `{pnN}`, `{za}`, `{zt0}`, `Uph`, `Upl`, `Upa`, `Uci`, `Ucj`, and `@cc` flag outputs.
- Vector lowering:
  - `LowerVECTOR_SHUFFLE`, `ReconstructShuffle`, `GenerateTBL`, `GeneratePerfectShuffle`
  - `LowerBUILD_VECTOR`, `ConstantBuildVector`, SIMD immediate helpers
  - `LowerINSERT_VECTOR_ELT`, `LowerEXTRACT_VECTOR_ELT`, `LowerINSERT_SUBVECTOR`, `LowerEXTRACT_SUBVECTOR`
  - `LowerVSETCC`, `LowerVECREDUCE`, `LowerVectorSRA_SRL_SHL`, `LowerDIV`
- SVE/fixed-length interaction:
  - `useSVEForFixedLengthVectorVT`
  - `LowerFixedLengthBuildVectorToSVE`
  - `LowerFixedLengthVECTOR_SHUFFLEToSVE`
  - scalable predicate promotion and packed SVE container handling.
- Memory and intrinsic hooks:
  - `getTgtMemIntrinsic`
  - `getOptimalMemOpType`
  - `findOptimalMemOpLowering`
  - `lowerInterleavedLoad`
  - `lowerInterleavedStore`
  - `lowerDeinterleaveIntrinsicToLoad`
  - `lowerInterleaveIntrinsicToStore`
- Profitability/legal hooks:
  - `isFPImmLegal`
  - `isLegalAddressingMode`
  - `isLegalAddImmediate`
  - `isLegalAddScalableImmediate`
  - `isFMAFasterThanFMulAndFAdd`
  - `isDesirableToCommuteWithShift`

**Dependencies**

This code depends heavily on LLVM CodeGen infrastructure:

- `SelectionDAG`, `SDValue`, `SDNode`, `EVT`, `MVT`, `SDLoc`.
- AArch64 target definitions: `AArch64ISD`, `AArch64::`, `AArch64_AM`, `AArch64_IMM`, `AArch64CC`, `AArch64Subtarget`, `AArch64RegisterInfo`.
- IR-layer helpers for some transforms: `IRBuilder`, `Intrinsic`, `FixedVectorType`, `ScalableVectorType`, `LoadInst`, `StoreInst`, `ShuffleVectorInst`.
- ABI/function state: `MachineFunction`, `MachineFrameInfo`, `AArch64FunctionInfo`.
- Generated register matcher include: `AArch64GenAsmMatcher.inc`.

**Integration Role**

This file is central glue between LLVM IR/SelectionDAG and AArch64 machine instruction selection. Many nodes returned here are target-specific DAG opcodes that later TableGen patterns or custom instruction selectors turn into actual instructions. The inline asm code affects frontend compatibility and register allocation constraints. The memory intrinsic and interleaving routines run before final codegen to replace generic IR idioms with AArch64 NEON/SVE intrinsics such as `ld2`, `st3`, `tbl`, and related structured operations.

**Risks**

- ABI correctness is fragile in varargs lowering; offsets, pointer size, ILP32 handling, Darwin/Windows/AAPCS differences, and Arm64EC `x4` behavior must match platform ABI exactly.
- Vector shuffle lowering has many pattern recognizers; incorrect masks can silently produce wrong lane ordering, especially with endian-sensitive paths and undef/poison lanes.
- SVE fixed-length lowering has many legality gates. Incorrect `useSVEForFixedLengthVectorVT` decisions could produce illegal scalable operations or miss NEON paths.
- Inline asm constraints are user-visible ABI/toolchain behavior. Register class selection mistakes can reject valid asm, accept invalid asm, or allocate registers with wrong size/class.
- PAC handling in return/block address paths must preserve security semantics while still working on targets without architectural PAC support.
- IR rewriting helpers such as `optimizeExtendOrTruncateConversion` directly replace and erase instructions; profitability guards are important because `tbl` materialization can increase code size.
- Memory intrinsic metadata must correctly describe load/store size, alignment, volatility, and temporal flags or later scheduling/aliasing decisions may be wrong.

**Study Notes**

Read this chunk as several independent lowering clusters rather than one linear algorithm. The vector section is the densest: it first tries cheap canonical forms such as `DUP`, `REV`, `EXT`, `ZIP`, `UZP`, `TRN`, `INS`, widened masks, and perfect shuffles, then falls back to `TBL`. For constants, it prefers AArch64 AdvSIMD modified immediates, then SVE splats, then fallback materialization.

For ABI work, compare the three `Lower*_VASTART` variants: Darwin stores one pointer, Windows chooses GPR-save or stack state with Arm64EC special handling, and AAPCS writes the full five-field `va_list`. For inline asm, trace from constraint parsing to register class selection to operand lowering; that explains how LLVM maps textual constraints into AArch64 physical or virtual register requirements.

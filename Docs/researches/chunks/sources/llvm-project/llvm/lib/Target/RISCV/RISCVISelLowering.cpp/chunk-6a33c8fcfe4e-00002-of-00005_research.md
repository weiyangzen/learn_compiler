## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp`

**Purpose**

This chunk is a large middle section of RISC-V SelectionDAG lowering. It translates LLVM generic DAG operations, vector shuffles, vector memory ops, scalar/vector FP/integer conversions, TLS/global addressing, intrinsics, reductions, selects, and subvector operations into RISC-V-specific `RISCVISD::*` nodes or legal fallback DAG shapes.

The visible code is especially RVV-heavy: it lowers fixed-length vectors through scalable container vectors, manages VL/mask operands, chooses specialized shuffle forms, and handles target-extension-specific paths for Zvbb/Zvbc/Zvzip/Zvabd/Zicond/Zfa/P/XAndes/XRivos/VCIX and others.

**Important Symbols And Behavior**

- `lowerVECTOR_SHUFFLE(...)` visible tail:
  - Recognizes deinterleave/interleave, slide-pair, rotate, spread, compress, and gather-like shuffles.
  - Uses specialized nodes such as `RI_VUNZIP2A_VL`, `RI_VZIP2A_VL`, `VPAIRE_VL`, `VPAIRO_VL`, `VRGATHER_VV_VL`, `VRGATHEREI16_VV_VL`, `VECTOR_COMPRESS`, `VSELECT`.
  - Contains several LMUL/VLEN heuristics to avoid expensive high-LMUL gathers.

- `isShuffleMaskLegal(...)`:
  - Allows splats broadly, rejects `i1` vectors, and allows reverse masks, element rotates via masked slide pairs, and interleave masks.

- Count/bit operations:
  - `lowerCTLZ_CTTZ_ZERO_POISON` lowers leading/trailing zero counts through FP conversion and exponent extraction when vector bit-count instructions are unavailable.
  - `lowerVPCttzElements` and `lowerCttzElts` use `VFIRST_VL`, with non-zero-poison forms mapping `-1` to VL.

- Unaligned vector memory:
  - `expandUnalignedRVVLoad/Store` re-express unaligned vector memory as equivalent byte-vector loads/stores.
  - `expandUnalignedVPLoad/VPStore` do similar for VP memory ops, but only for all-ones masks; masked unaligned VP memory is explicitly a FIXME.

- Constants and FP constants:
  - `lowerConstant` chooses between inline materialization and constant-pool lowering based on `useConstantPoolForLargeInts`, materialization cost, opt-size, and two-register sequences.
  - `lowerConstantFP` lowers legal Zfa floating immediates through `RISCVISD::FLI`, optionally followed by `FNEG`.

- Scalar control/memory:
  - `LowerPREFETCH` drops unsupported instruction-prefetch for `XMIPSCBOP`.
  - `LowerATOMIC_FENCE` simplifies fences for `Ztso` and single-thread fences to `MEMBARRIER`.

- FP classification/min/max/sign ops:
  - `LowerIS_FPCLASS` maps LLVM `IS_FPCLASS` masks to RISC-V `FCLASS`/`FCLASS_VL`.
  - `lowerFMAXIMUM_FMINIMUM` preserves NaN-propagating semantics by merging NaN operands before using RISC-V min/max.
  - `lowerFABSorFNEG` and `lowerFCOPYSIGN` implement `f16`/`bf16` sign manipulation via integer moves and masks.

- Main dispatcher:
  - `RISCVTargetLowering::LowerOperation` is the central integration point.
  - It dispatches many `ISD::*` operations to helper lowerings, including vectors, FP conversions, reductions, intrinsics, TLS/global addresses, loads/stores, selects, shifts, trampoline/cache ops, VP operations, and partial dot-product reductions.

- Vector conversion/splitting helpers:
  - `isPromotedOpNeedingSplit`, `SplitVectorOp`, `SplitVectorReductionOp`, and `SplitStrictFPVectorOp` handle cases where promoted `f16`/`bf16` vectors need splitting because equivalent `f32` vector types are illegal.
  - `lowerVectorFPExtendOrRound` and `lowerStrictFPExtendOrRoundLike` handle RVV’s limited one-step widening/narrowing rules, using `f32` intermediates and round-to-odd for double-rounding cases.

- Address lowering:
  - `getAddr` selects PIC/GOT, small/medium/large code model sequences, external weak handling, tagged-global constraints, and vendor `QC_E_LI`.
  - TLS helpers cover LocalExec, InitialExec, General/Local Dynamic, TLSDESC, and emulated TLS fallback.

- Select and branch lowering:
  - `lowerSelectToBinOp` rewrites selects into bitwise/arithmetic idioms when profitable.
  - `lowerSELECT` handles packed P-extension vectors through integer bitcasts, vector selects through splatted masks, Zicond/CZERO lowering, FP-in-GPR selection for Zfinx, and branch-based `SELECT_CC`.
  - `lowerBRCOND` folds integer `SETCC` into `BR_CC`.

- Intrinsic lowering:
  - `LowerINTRINSIC_WO_CHAIN`, `LowerINTRINSIC_W_CHAIN`, and `LowerINTRINSIC_VOID` map many RISC-V intrinsics to custom DAG nodes.
  - Visible intrinsic classes include scalar crypto/bitmanip, tuple insert/extract, thread pointer, vector moves, fixed-vector segment load/store wrappers, vector crypto EGW validation, VCIX processing, and scalar operand promotion.

- Reductions:
  - `getRVVReductionOp`, `lowerVectorMaskVecReduction`, `lowerVECREDUCE`, `lowerFPVECREDUCE`, and `lowerVPREDUCE` lower integer, mask, FP, and VP reductions to RVV reduction nodes.
  - FP maximum/minimum variants explicitly handle NaN propagation when required.

- Vector element/subvector operations:
  - `lowerINSERT_VECTOR_ELT` and `lowerEXTRACT_VECTOR_ELT` use RVV slide/move patterns, with special paths for `i1`, `f16`/`bf16`, RV32 `i64`, exact VLEN, and P-extension packed vectors.
  - `lowerINSERT_SUBVECTOR` handles mask bitcasts, fixed-length-to-scalable conversions, exact VLEN subregister decomposition, and slide-up fallback.
  - `lowerEXTRACT_SUBVECTOR` begins in this chunk and mirrors mask/vector-register concerns, but the chunk ends mid-function.

**Dependencies And Configuration Inputs**

- Heavy dependency on LLVM SelectionDAG APIs: `SelectionDAG`, `SDValue`, `SDLoc`, `MVT`, `EVT`, `SDNodeFlags`, `MachineMemOperand`, `MachinePointerInfo`.
- Target feature gates are central:
  - RVV: `hasVInstructions`, `getRealMinVLen`, `getRealVLen`, `getELen`.
  - Vector extensions: `Zvbb`, `Zvbc`, `Zvabd`, `Zvzip`, crypto vector extensions.
  - Scalar extensions/vendors: `Zfa`, `Ztso`, `Zicond`, `Zfinx`, `P`, `XAndesBFHCvt`, `XRivosVizip`, `XMIPSCBOP`, `Xqcili`, VCIX.
- ABI/codegen dependencies include code model, PIC mode, TLS model, soft/hard float ABI, endianness, RV32/RV64, tagged globals, and Linux `clear_cache`.

**Integration Role**

This code sits between target-independent LLVM DAG legalization and RISC-V instruction selection. It creates target-specific DAG nodes that later TableGen patterns, pseudo expansion, register allocation, and post-isel combines can turn into concrete RISC-V instructions. For RVV fixed-length vectors, it repeatedly converts to scalable container types, attaches VL/mask operands, then converts results back.

**Risks And Sharp Edges**

- Many paths rely on exact feature predicates; incorrect subtarget gating can produce illegal nodes or miss better instructions.
- Fixed-length vector lowering is sensitive to VLEN knowledge. Unknown VLEN often forces slide-based code instead of subregister manipulation.
- Shuffle lowering has substantial heuristic complexity; performance regressions are plausible around high LMUL, gather cost, and mask widening.
- Unaligned VP load/store only supports all-ones masks; real masked unaligned accesses fall back.
- Several paths use `assert`/`llvm_unreachable` for assumptions about types, element sizes, or intrinsic forms.
- NaN behavior is carefully preserved for `fmaximum/fminimum` and FP reductions; changing these paths risks semantic bugs.
- Trampoline generation encodes real instructions and offsets manually, so branch protection layout and cache-flush ranges are ABI-sensitive.

**Study Notes**

Read this chunk as a catalog of RISC-V lowering policy rather than isolated helpers. The recurring pattern is: check legality/features, convert fixed vectors to scalable containers, compute default mask/VL, emit a `RISCVISD::*_VL` node, then convert back if needed. The most important mental models are RVV LMUL/VLEN constraints, mask type handling, and when lowering chooses subregister operations versus slides/gathers.

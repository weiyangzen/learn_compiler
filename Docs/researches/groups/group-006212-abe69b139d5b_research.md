## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsPowerPC.td`
- Purpose: master TableGen catalog for PowerPC LLVM intrinsics, covering scalar PPC ops, AltiVec/VSX, HTM, atomic/AMO, crypto, MMA/DMR, XL-compat builtins, and assorted ISA-version-specific features under the `llvm.ppc.*` namespace.
- Important symbols/configuration: repeated `let TargetPrefix = "ppc"` blocks; reusable bases `PowerPC_Vec_Intrinsic` and `PowerPC_VSX_Intrinsic`; MMA multiclasses `PowerPC_MMA_ACC_*` and `PowerPC_MMA_DMR_*`; many convenience vector classes (`PowerPC_Vec_BBB_Intrinsic`, `...WWW...`, `...DDD...`, etc.) that encode fixed type shapes and `IntrNoMem`.
- Dependencies: relies heavily on core intrinsic TableGen machinery (`Intrinsic`, `DefaultAttrsIntrinsic`, `ClangBuiltin`, `LLVMMatchType`, `ImmArg`, `NoCapture`, memory-effect properties). Builtins are explicitly tied to Clang spellings like `__builtin_altivec_*`, `__builtin_vsx_*`, `__builtin_ppc_*`.
- Integration role: this file is the ABI contract between frontends/IR and PPC backend lowering. Attribute choices encode optimizer-visible semantics: immediate operands, side effects, memory access class, and whether tuple-like returns are used for MMA/DMR helpers.
- Risks: correctness depends on exact attribute modeling. Misplaced `ImmArg`, missing `IntrHasSideEffects`, or wrong memory flags could miscompile barriers, HTM, atomic helpers, FPSCR access, or fault/crypto operations. The file is also large and pattern-heavy, so copy/paste drift is a real maintenance hazard.
- Study notes: useful landmarks are scalar non-AltiVec intrinsics first, then reusable vector/VSX class definitions, then bulk AltiVec/VSX declarations, then HTM/MMA/atomics/vendor-compat tails. The repeated pattern of “builtin name + typed signature + property list” is the main reading strategy.

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCV.td`
- Purpose: primary RISC-V intrinsic definition file for LLVM, spanning atomics, bitmanip, may-be ops, the full RVV intrinsic framework, scalar/vector crypto, several optional extensions, and inclusion of vendor extension files.
- Important symbols/configuration: `RISCVVIntrinsic` is the central metadata carrier, with `ScalarOperand`, `VLOperand`, and `IsFPIntrinsic`; `NoScalarOperand` and `NoVLOperand` are sentinel constants; a very large set of reusable classes/multiclasses (`RISCVUSLoad`, `RISCVBinaryAAX`, `RISCVReduction`, `RISCVConversionRoundingMode`, etc.) generate masked/unmasked/vector-scalar/vector-vector variants systematically.
- Dependencies: depends on core TableGen intrinsics plus trait helpers like `LLVMScalarOrSameVectorWidth`, `LLVMVectorOfBitcastsToInt`, `LLVMVectorElementType`, `LLVMMatchType`; includes vendor files `IntrinsicsRISCVXTHead.td`, `Xsf`, `XCV`, `XAndes`, `XMIPS`, which in turn reuse classes defined here.
- Integration role: this is effectively the schema for RVV IR surface area. The backend can inspect `RISCVVIntrinsic` metadata to know which operand is VL or scalar, while frontends and passes rely on the generated intrinsic IDs and exact type-polymorphic signatures.
- Risks: the vector framework is extremely metadata-sensitive. Wrong `VLOperand`, `ScalarOperand`, or masking/policy immediates will break lowering or legalization. Fault-only-first loads are intentionally modeled with weaker/default memory properties because VL is treated like a side effect; that special-case is easy to mishandle.
- Study notes: read in layers. First understand the generic RVV class taxonomy, then the multiclass generators, then the mass-produced `defm` sections. Many later extension sections are concise only because the earlier class framework encodes most semantics.

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCVXAndes.td`
- Purpose: Andes vendor-extension addendum under the `llvm.riscv.*` prefix.
- Important symbols/configuration: scalar Andes performance ops (`int_riscv_nds_ffb`, `ffzmism`, `ffmism`, `flmism`) use generic integer polymorphism with `IntrNoMem` and `IntrSpeculatable`; vector Andes ops reuse parent-file RVV classes such as `RISCVConversionUnMasked`, `RISCVUSLoad`, `RISCVBinaryAAXRoundingMode`, and `RISCVTernaryWide`.
- Dependencies: explicitly depends on class definitions from `IntrinsicsRISCV.td`; no local helper classes are introduced.
- Integration role: extends the shared RISC-V intrinsic namespace with Andes-specific scalar and vector instructions while preserving the same masked/unmasked/vector typing conventions as base RVV intrinsics.
- Risks: because these defs piggyback on generic RVV classes, any mismatch between Andes instruction semantics and the reused class contract would be subtle. The file is compact, so semantic mistakes would likely be in class selection rather than signature spelling.
- Study notes: this file is mainly a mapping layer from Andes feature names to preexisting RVV intrinsic templates; it is best read alongside the corresponding template classes in `IntrinsicsRISCV.td`.

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCVXCV.td`
- Purpose: CORE-V vendor-extension intrinsic definitions for scalar RISC-V operations.
- Important symbols/configuration: local helper classes group common shapes for bitmanip, ALU, and MAC families (`ScalarCoreVBitManipGprGprIntrinsic`, `ScalarCoreVMacGprGPRImmIntrinsic`, etc.); many defs differentiate plain GPR/GPR forms from immediate-bearing MAC forms via `ImmArg`.
- Dependencies: relies on core `DefaultAttrsIntrinsic`/`Intrinsic`; unlike the Andes/T-Head/SiFive vector files, it does not depend on `RISCVVIntrinsic` because the content here is scalar.
- Integration role: supplies vendor-specific IR entry points for CORE-V custom arithmetic/bit manipulation/load operations, with optimizer-visible speculatability and side-effect information.
- Risks: immediate-position encoding matters for instructions like `bitrev` and MAC `*N`/`*RN` variants. `int_riscv_cv_elw_elw` is marked `IntrReadMem`, `IntrArgMemOnly`, and `IntrHasSideEffects`, so reclassification would affect scheduling/licm legality.
- Study notes: the naming convention is systematic: `cv_bitmanip_*`, `cv_alu_*`, `cv_mac_*`, `cv_elw_elw`. The helper classes make it easy to audit which families are speculatable and which require immediates.

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCVXMIPS.td`
- Purpose: tiny vendor-extension file exposing MIPS-branded RISC-V builtins.
- Important symbols/configuration: only three defs, all side-effecting no-memory barriers/hints: `int_riscv_mips_pause`, `..._ehb`, `..._ihb`, each with `ClangBuiltin` mapping and `IntrNoMem, IntrHasSideEffects`.
- Dependencies: only core intrinsic classes; no custom helpers.
- Integration role: gives Clang/LLVM IR named hooks for these instructions without introducing broader framework machinery.
- Risks: small file, but the `IntrHasSideEffects` flag is essential; dropping it would let optimizations erase or reorder barrier-like instructions.
- Study notes: this is purely declarative glue; there is no polymorphism or masking complexity here.

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCVXTHead.td`
- Purpose: T-Head vendor vector intrinsic definitions.
- Important symbols/configuration: introduces one custom masked class `RISCV_TH_VdotTernaryWideMasked` and one multiclass `RISCV_TH_VdotTernaryWide`, then instantiates four dot-product-like ops (`th_vmaqa`, `th_vmaqau`, `th_vmaqasu`, `th_vmaqaus`).
- Dependencies: depends directly on `RISCVVIntrinsic` and `RISCVTernaryWideUnMasked` from `IntrinsicsRISCV.td`; masked form adjusts the mask type relation with `LLVMScalarOrSameVectorWidth<2, llvm_i1_ty>`.
- Integration role: plugs T-Head packed-dot-product instructions into the same RVV-style intrinsic ecosystem, including masked and unmasked variants.
- Risks: the custom masked class differs from the generic `RISCVTernaryWideMasked`, so mask/source type relationships deserve attention during lowering and future refactors.
- Study notes: this is a minimal specialization file; the interesting part is not the four defs themselves but why T-Head needed a custom masked wide-ternary signature.

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCVXsf.td`
- Purpose: SiFive vendor-extension intrinsic file, mostly for custom vector/custom coprocessor style encodings plus tile/matrix operations.
- Important symbols/configuration: several generic custom-instruction classes encode opcode fields as immediates (`RISCVSFCustomVC_X`, `...XV`, `...XVV`, `...XVW`) with optional side effects and optional immediate scalar operands; additional helpers cover custom vector MAC (`RISCVSFCustomVMACC`), FP narrowing clip (`RISCVSFCustomVFNRCLIP*`), tile set/load/store, and matrix multiply (`RISCVSFCustomMatMul`).
- Dependencies: heavily reuses `RISCVVIntrinsic` and other RVV-style conventions from the main RISC-V file; uses TableGen `foreach` loops to generate many type-suffixed variants.
- Integration role: exposes a wide vendor surface while preserving enough structure for backend lowering: immediate opcode fields, VL location, scalar operand index, and side-effect classification are all encoded in the class templates.
- Risks: this file is dense with positional semantics. The custom classes overload operands with encoded bitfields (`bit<27-26>`, `bit<24-20>`, `bit<11-7>`, `sew`, `log2lmul>`), so argument ordering mistakes would be easy and serious. Several tile/matrix ops are marked side-effecting even when `IntrNoMem`, reflecting architectural state outside normal memory.
- Study notes: start with the custom class family, then the bulk `defm ""` expansions that synthesize many `sf_vc_*` names, then the more concrete extension groups: exponent helpers, MACs, clip ops, tile state ops, and matrix multiply.

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsSPIRV.td`
- Purpose: SPIR-V-specific LLVM intrinsic catalog under `llvm.spv.*`, covering type/name/decoration assignment, pointer/type manipulation, control-flow constructs, memory/resource operations, subgroup/wave ops, shader math helpers, and resource-handle APIs.
- Important symbols/configuration: defines `generic_ptr_ty : LLVMQualPointerType<4>` for generic-storage-class casting; mixes low-level IR-construction intrinsics (`assign_type`, `assign_ptr_type`, `gep`, `switch`, `loop_merge`) with higher-level shader/resource builtins (`resource_sample*`, `resource_getdimensions*`, subgroup ops, barriers).
- Dependencies: uses core intrinsic machinery plus many polymorphic helpers (`LLVMMatchType`, `LLVMScalarOrSameVectorWidth`, `LLVMVectorElementType`); several entries are bound to Clang builtins such as subgroup queries and group barrier builtins.
- Integration role: acts as the SPIR-V backend/frontend bridge for concepts that do not map cleanly onto generic LLVM IR, especially SPIR-V decorations, storage classes, resource handles, subgroup semantics, and image/sampler operations.
- Risks: many intrinsics are semantically rich but only weakly typed via `llvm_any_ty`/`llvm_vararg_ty`, so misuse can slip through until later translation stages. Memory and convergence attributes are critical here: barriers, subgroup ops, masked gather/scatter, and resource counter updates depend on exact flags for legality and optimization safety.
- Study notes: the file naturally splits into four strata: SPIR-V metadata/control-flow construction intrinsics, generic math/subgroup helpers, resource/image/pointer APIs, and storage-class/decorations utilities. The broad use of polymorphic `any` types signals that much semantic checking is deferred to SPIR-V translation/lowering logic rather than TableGen alone.

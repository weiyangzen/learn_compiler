## `sources/llvm-project/clang/lib/CIR/Lowering/DirectToLLVM/LowerToLLVM.cpp`
- Purpose: main CIR-to-LLVM dialect lowering implementation, plus the top-level pass pipeline that eventually translates an MLIR `ModuleOp` into `llvm::Module`.
- Important symbols: `convertTypeForMemory`, `emitFromMemory`, `emitToMemory`, `prepareTypeConverter`, `rewriteCallOrInvoke`, `ConvertCIRToLLVMPass`, `buildCtorDtorList`, `buildGlobalAnnotationsVar`, `lowerDirectlyFromCIRToLLVMIR`. The generated lowering pattern list comes from `CIRLowering.inc`.
- Dependencies: heavy MLIR conversion stack (`LLVM`, `OpenMP`, dialect conversion, translation APIs), CIR dialect/types/attrs/passes, `LoweringHelpers.cpp`, `MissingFeatures`, and LLVM support/data structures.
- Integration role: this is the central bridge from CIR semantics to LLVM dialect ops. It lowers constants, globals, calls, control flow, atomics, exceptions, vectors, complex numbers, bitfields, inline asm, TLS, vtables/VTTs, and module metadata before handing off to MLIR’s LLVM IR exporter.
- Risks: many paths are guarded by `assert(!MissingFeatures::...)` or explicit `emitError`/`failure`, so unsupported features fail hard rather than degrading gracefully. Several cases are explicitly NYI (`AwaitOp`, non-array `GetElementOp`, some intrinsic/ABI corners). Bool memory-vs-scalar representation is specially handled, which is a common source of subtle load/store bugs.
- Study notes: the file is easiest to read in layers: helpers and type conversion first, then attribute/global lowering, then per-op `matchAndRewrite` patterns, then pass assembly in `runOnOperation`, then the final `lowerDirectlyFromCIRToLLVMIR` entrypoint.

## `sources/llvm-project/clang/lib/CIR/Lowering/DirectToLLVM/LowerToLLVM.h`
- Purpose: public declarations for the direct CIR-to-LLVM lowering layer.
- Important symbols: `lowerCirAttrAsValue`, `convertLinkage`, `convertSideEffectForCall`, and `LLVMBlockAddressInfo`.
- Dependencies: MLIR LLVM dialect/attrs, dialect conversion, CIR dialect, and CIR op interfaces.
- Integration role: `LLVMBlockAddressInfo` is the shared state object used by label/block-address lowering to defer resolution until `BlockTagOp`s exist; the generated pattern declarations from `CIRLowering.inc` define the lowering class interfaces implemented in `LowerToLLVM.cpp`.
- Risks: `LLVMBlockAddressInfo::blockTagOpIndex` is stateful pass-local bookkeeping; correctness depends on a single pass instance managing all label/block-address rewrites coherently.
- Study notes: this header is small but important for understanding how the large `.cpp` file is structured around generated pattern classes and deferred block-address patching.

## `sources/llvm-project/clang/lib/CIR/Lowering/DirectToLLVM/LowerToLLVMIR.cpp`
- Purpose: registers the CIR dialect’s LLVM IR translation interface for the final MLIR-to-LLVM-IR step.
- Important symbols: `CIRDialectLLVMIRTranslationInterface`, `convertOperation`, `amendOperation`, `amendFunction`, `amendModule`, `registerCIRDialectTranslation`.
- Dependencies: MLIR LLVM translation interfaces, CIR dialect registration, LLVM `Module`/metadata APIs.
- Integration role: after CIR has been lowered to LLVM dialect, this file handles CIR-namespaced attributes that still need LLVM IR representation, notably function attrs with `cir.` prefixes and AMDGPU-related module flags/metadata.
- Risks: support is intentionally narrow. `amendFunction` only materializes string-valued attrs, and `amendModule` only recognizes `cir.amdhsa_code_object_version` and `cir.amdgpu_printf_kind`; other CIR attrs are effectively ignored here.
- Study notes: the `convertOperation` special-case for `mlir::LLVM::ZeroOp` is a small but notable escape hatch in the translation layer, ensuring null constants are mapped correctly in the LLVM IR module translation state.

## `sources/llvm-project/clang/lib/CIR/Lowering/LoweringHelpers.cpp`
- Purpose: reusable helpers for CIR lowering, mainly constant-array materialization and small integer bit-manipulation builders.
- Important symbols: `convertStringAttrToDenseElementsAttr`, `lowerConstArrayAttr`, `convertToDenseElementsAttrImpl`, `getConstAPInt`, `createShL`, `createAShR`, `createAnd`, `createLShR`.
- Dependencies: CIR const attrs/types, MLIR dense attribute APIs, LLVM dialect constant/bitwise ops, and `MissingFeatures`.
- Integration role: `LowerToLLVM.cpp` uses these helpers to turn CIR constant arrays into dense MLIR attributes when possible and to implement bitfield lowering with compact shift/mask builders.
- Risks: array lowering only covers string, integer, and FP element kinds; other element types fall back or fail. The recursive dense conversion path treats `ZeroAttr`/`UndefAttr` as zero-filled slots, which is intentional but worth remembering when tracing initializer semantics.
- Study notes: this file is a good place to understand when lowering prefers a compact `DenseElementsAttr` constant versus a region-based element-by-element LLVM aggregate initializer.

## `sources/llvm-project/clang/lib/CMakeLists.txt`
- Purpose: top-level build composition for `clang/lib`.
- Important configuration: `CLANG_INCLUDE_TESTS` gates `Testing`, and `CLANG_ENABLE_CIR` gates `add_subdirectory(CIR)`.
- Dependencies: CMake build graph only; this file does not express code-level dependencies.
- Integration role: the CIR lowering code in this work item is only built when `CLANG_ENABLE_CIR` is enabled, so repository users can compile Clang without CIR support.
- Risks: any CIR code changes are inert in builds where `CLANG_ENABLE_CIR` is off, which can hide integration breakage until CIR-enabled configurations run.
- Study notes: for subset-A research, this file mainly confirms that CIR is an optional Clang library subtree rather than an always-on dependency.

## `sources/llvm-project/clang/lib/CodeGen/ABIInfo.cpp`
- Purpose: shared, target-independent implementations for `ABIInfo` and `SwiftABIInfo`.
- Important symbols: `ABIInfo::isHomogeneousAggregate`, `isPromotableIntegerTypeForABI`, `getNaturalAlignIndirect`, `appendAttributeMangling`, `getOptimalVectorMemoryType`, and `SwiftABIInfo::occupiesMoreThan` / `shouldPassIndirectly`.
- Dependencies: `CodeGenTypes`, `CGCXXABI`, AST layout/type queries, target parsing/priorities, LLVM type utilities.
- Integration role: this is core non-CIR CodeGen ABI infrastructure. It decides default ABI classification properties that target-specific ABI implementations inherit or override.
- Risks: several methods are intentionally stubby defaults (`EmitMSVAArg` ignored, `createCoercedLoad` returns `nullptr`, `createCoercedStore` no-op, Arm64EC vararg classification `llvm_unreachable`). Callers must rely on target overrides where needed.
- Study notes: `isHomogeneousAggregate` is the densest logic here; it recursively inspects arrays, C++ bases, fields, unions, empty records, and padding, and is central to ABI decisions on many targets.

## `sources/llvm-project/clang/lib/CodeGen/ABIInfo.h`
- Purpose: declares the abstract ABI policy interfaces used by Clang CodeGen.
- Important symbols: `ABIInfo` virtual hooks for `computeInfo`, `EmitVAArg`, homogeneous-aggregate checks, indirect passing helpers, mangling helpers, coercion hooks, and Arm64EC vararg classification; `SwiftABIInfo` for Swift calling convention decisions.
- Dependencies: Clang AST/type/attr APIs and LLVM calling-convention/type declarations.
- Integration role: target ABI implementations derive from these classes to classify function arguments/returns and to control ABI-sensitive lowering decisions throughout CodeGen.
- Risks: the interface exposes many optional hooks with conservative defaults, so behavior can silently fall back to generic handling unless a target overrides it.
- Study notes: `RuntimeCC` and the indirect-passing helpers are useful orientation points when tracing how target ABIs influence function signatures and varargs lowering.

## `sources/llvm-project/clang/lib/CodeGen/ABIInfoImpl.cpp`
- Purpose: implements the generic/default ABI classifier and a large set of reusable CodeGen ABI utilities.
- Important symbols: `DefaultABIInfo::classifyArgumentType`, `classifyReturnType`, `computeInfo`, `EmitVAArg`; utility functions like `isAggregateTypeForABI`, `getRecordArgABI`, `useFirstFieldIfTransparentUnion`, `emitVoidPtrVAArg`, `EmitVAArgInstr`, `isEmptyRecord`, and `isSingleElementStruct`.
- Dependencies: `ABIInfoImpl.h`, `CodeGenFunction`, `CGCXXABI`, AST layout/type inspection, and LLVM IRBuilder helpers.
- Integration role: provides the fallback ABI policy used by many targets, plus shared helper logic for struct/union classification, transparent unions, varargs handling, empty-record checks, and SIMD-record detection.
- Risks: the generic `EmitVAArgInstr` path asserts against several ABIArgInfo forms and explicitly cannot handle some ABI-impacting byval cases; it is only safe for the limited direct/extend/indirect patterns it expects.
- Study notes: this file is the practical companion to `ABIInfo.h`: it shows the default decision tree for passing aggregates indirectly, extending promotable integers, and delegating C++-specific record decisions back into `CGCXXABI`.

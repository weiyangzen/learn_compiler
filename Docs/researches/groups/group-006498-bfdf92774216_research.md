## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYMCCodeEmitter.cpp`
- Purpose: lowers `MCInst` to CSKY machine-code bytes and records relocation fixups for the MC layer.
- Important symbols: `addFixup` marks selected `CSKY::Fixups` as PC-relative; `CSKYMCCodeEmitter::encodeInstruction` handles normal encoding plus pseudo expansion; `getTargetFixup` maps `MCSpecifierExpr` specifiers like `S_ADDR_HI16`, `S_GOTPC`, `S_PLT_IMM18_BY4` to target fixup kinds.
- Encoding helpers: `getImmOpValue*`, `getRegSeqImmOpValue`, `getRegisterSeqOpValue`, `getImmJMPIX`, `getBranchSymbolOpValue`, `getCallSymbolOpValue`, `getBareSymbolOpValue` convert operands into instruction-field encodings or emit `MCFixup`s when expressions are unresolved.
- Integration role: sits between TableGen-generated `getBinaryCodeForInstr` / `CSKYGenMCCodeEmitter.inc` and the assembler/object writer; `createCSKYMCCodeEmitter` is the registration hook used by target init.
- Pseudo handling: `expandJBTF`, `expandNEG`, `expandRSUBI`, and opcode remaps in `encodeInstruction` synthesize legal concrete instructions (`NOT`+`ADDI`, `BF16/BT16` + branch/jump, `BSR32`, `BR16/32`, `LRW*`, rotated/compare rewrites).
- Risks/study notes: fixup offsets are manually patched (`Fixups.back().setOffset(2)` in `expandJBTF`), so expansion size assumptions are critical; many helpers `assert`/`llvm_unreachable` on unexpected operand forms, so upstream instruction selection and asm parsing must normalize operands correctly.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYMCTargetDesc.cpp`
- Purpose: central MC-target registration for CSKY plus a small `MCInstrAnalysis` implementation.
- Important symbols: `createCSKYMCAsmInfo`, `createCSKYMCInstrInfo`, `createCSKYMCRegisterInfo`, `createCSKYMCSubtargetInfo`, `createELFStreamer`, `createCSKY*TargetStreamer`, and `LLVMInitializeCSKYTargetMC`.
- Configuration details: frame CFA is initialized from `CSKY::R14`; register info uses `CSKY::R15` as the return address/root init register; empty CPU defaults to `"generic"`.
- Integration role: binds together asm backend, code emitter, instruction printer, streamers, subtarget info, and instruction analysis through `TargetRegistry`.
- `CSKYMCInstrAnalysis::evaluateBranch` computes branch/jump targets from immediates and applies 4-byte alignment masking for `LRW16/LRW32/JSRI32/JMPI32`.
- Risks/study notes: target calculation logic depends on operand ordering conventions (`last operand` for many branches); only ELF object streaming is supported here, and non-ELF returns `nullptr` for object target streamer.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYMCTargetDesc.h`
- Purpose: public MC-layer declarations for CSKY target construction and generated enum exposure.
- Important symbols: `createCSKYELFObjectWriter`, `createCSKYAsmBackend`, `createCSKYMCCodeEmitter`, and generated register/instruction/subtarget enums via `CSKYGen*.inc`.
- Dependencies: forward-declares MC classes to keep compile coupling low; includes `MCTargetOptions`.
- Integration role: shared header used by MC target-description implementation and other CSKY backend components that need MC constructors or generated enums.
- Risks/study notes: duplicate forward declaration of `MCRegisterInfo` is harmless but noisy; real behavior lives in generated includes and corresponding `.cpp` files.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYTargetStreamer.cpp`
- Purpose: implements CSKY-specific target streamer and constant-pool emission.
- Important symbols: `CSKYConstantPool::emitAll`, `addEntry`, `clearCache`; `CSKYTargetStreamer::addConstantPoolEntry`, `emitCurrentConstantPool`, `finish`; asm streamer attribute emitters.
- Constant-pool behavior: caches plain integer constants by value and symbol/specifier-based entries by `(symbol, specifier)` via `ConstantMap`; supports optional `AdjustExpr` rewriting for specifier expressions.
- Integration role: used by MC streaming to accumulate per-section constant-pool entries and emit `.csky_attribute` directives for asm output.
- Output details: emits `MCDR_DataRegion` / `MCDR_DataRegionEnd`, aligns each entry to its natural size, labels it, then emits the value.
- Risks/study notes: `ConstantCounter` only tracks whether anything was added, not current pool size; cache reuse differs for raw constants versus symbol-based expressions; attribute hooks in base streamer are mostly stubs.

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYTargetStreamer.h`
- Purpose: declarations for CSKY constant-pool support and target streamers.
- Important symbols: `CSKYConstantPool`, `CSKYTargetStreamer`, `CSKYTargetAsmStreamer`, and `DenseMapInfo<CSKYTargetStreamer::SymbolIndex>`.
- Data structures: `CSKYConstantPool` stores `ConstantPoolEntry` vectors plus a cache of integer constants; `CSKYTargetStreamer` owns the pool and a `DenseMap` keyed by symbol/specifier.
- Integration role: bridges generic `MCStreamer` with CSKY-specific constant-pool and attribute semantics.
- Risks/study notes: `DenseMapInfo` uses the same `{nullptr, S_Invalid}` sentinel for empty and tombstone keys, which is atypical and worth scrutiny because dense maps normally require distinct keys.

## `sources/llvm-project/llvm/lib/Target/CSKY/TargetInfo/CMakeLists.txt`
- Purpose: build definition for the lightweight `LLVMCSKYInfo` component.
- Important configuration: builds `CSKYTargetInfo.cpp`, links against `MC` and `Support`, and adds the library to LLVM component `CSKY`.
- Integration role: this is the target-registration layer that makes the target visible before fuller MC/codegen libraries are linked.
- Risks/study notes: minimal target-info library means all actual backend behavior is elsewhere; build failures here typically reflect missing target-registration symbols.

## `sources/llvm-project/llvm/lib/Target/CSKY/TargetInfo/CSKYTargetInfo.cpp`
- Purpose: defines the singleton `Target` object and registers the CSKY target triple.
- Important symbols: `getTheCSKYTarget()` and `LLVMInitializeCSKYTargetInfo()`.
- Registration detail: `RegisterTarget<Triple::csky>` exposes backend name `"csky"`, description `"C-SKY"`, and feature group `"CSKY"`.
- Integration role: foundational target-discovery entrypoint used by LLVM target initialization.
- Risks/study notes: no extra logic here; correctness depends on the rest of the backend registering against the same singleton target.

## `sources/llvm-project/llvm/lib/Target/CSKY/TargetInfo/CSKYTargetInfo.h`
- Purpose: declaration header for the CSKY `Target` singleton accessor.
- Important symbols: forward declaration of `Target` and `getTheCSKYTarget()`.
- Integration role: included anywhere the backend needs the canonical target handle for registration.
- Risks/study notes: intentionally tiny; comments say `.cpp` in header banner, which is cosmetic only.

## `sources/llvm-project/llvm/lib/Target/DirectX/CBufferDataLayout.cpp`
- Purpose: computes constant-buffer allocation sizes, including legacy HLSL packing rules.
- Important symbols: private `LegacyCBufferLayout`, nested `LegacyStructLayout`, `applyRowAlign`, `getTypeAllocSize`, `getStructLayout`, and public `CBufferDataLayout::getTypeAllocSizeInBytes`.
- Layout rules: legacy mode uses 16-byte row alignment, store size instead of ABI alignment for scalars, row-aligned array elements, and cached per-`StructType` layouts with element offsets.
- Dependencies: relies on `DataLayout`, LLVM IR type classes, and `TypeSize`.
- Integration role: utility for DXIL/HLSL lowering where cbuffer layout must match DirectX packing semantics rather than generic LLVM layout.
- Risks/study notes: arrays with zero elements and scalable sizes are handled only as visible here; `getElementLegacyOffset` exists but is not used in this file, suggesting consumers elsewhere or future use.

## `sources/llvm-project/llvm/lib/Target/DirectX/CBufferDataLayout.h`
- Purpose: public wrapper for querying cbuffer allocation size under normal or legacy layout.
- Important symbols: `CBufferDataLayout`, constructor flag `IsLegacy`, and owned `LegacyCBufferLayout`.
- Integration role: lets other DirectX backend code pick standard `DataLayout` sizing or HLSL legacy packing through one interface.
- Risks/study notes: API surface is intentionally narrow; only size queries are exposed, not per-field offset queries.

## `sources/llvm-project/llvm/lib/Target/DirectX/CMakeLists.txt`
- Purpose: build script for the DirectX backend, including TableGen outputs and subcomponents.
- Important configuration: creates `DirectXCommonTableGen`; defines `DirectXCodeGen` target with many passes and support files; links analysis, codegen, DXIL writer/desc/info, HLSL frontend, MC, target, and transform utilities.
- TableGen inputs: `DirectX.td` generates subtarget/instr/register info; `DXIL.td` generates `DXILOperation.inc`.
- Integration role: top-level assembly point for DirectX target codegen plus nested `MCTargetDesc`, `TargetInfo`, `DirectXIRPasses`, and `DXILWriter`.
- Risks/study notes: this backend depends on many LLVM subsystems; `DXILOperation.inc` is ABI-defining for opcode metadata and consumed broadly.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXContainerGlobals.cpp`
- Purpose: `ModulePass` that emits DXContainer metadata blobs as private globals in named sections.
- Important symbols: `DXContainerGlobals`, helpers `getFeatureFlags`, `computeShaderHash`, `buildSignature`, `addRootSignature`, `addPipelineStateValidationInfo`, `addResourcesForPSV`, `buildContainerGlobal`.
- Dependencies: analyses for shader flags, root signatures, DXIL metadata, resource types/resources; binary structs from `DXContainer.h` and `DXContainerPSVInfo.h`.
- Integration role: packages backend analysis results into `dx.sfi0`, `dx.hash`, `dx.isg1`, `dx.osg1`, `dx.rts0`, and `dx.psv0` globals, then appends them to `llvm.compiler.used`.
- Behavior details: shader hash is MD5 of the `dx.dxil` global payload; root signatures are skipped for library profile; PSV resource bindings are derived from resource maps and type info.
- Risks/study notes: several paths are explicitly incomplete or hardcoded (`FIXME` for graphics signatures, TODO for richer PSV fields and atomic64 flags); code assumes one entry point in non-library/non-root-signature modules.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXIL.td`
- Purpose: master TableGen schema for DXIL opcodes, op classes, shader stages, overload types, versioned attributes, and intrinsic-lowering metadata.
- Important symbols: `Version`, `DXILOpParamType`, `DXILOpClass`, `DXILShaderStage`, `DXILAttribute`, `IntrinSelect`, `DXILOp`, and concrete op records like `Abs`, `CreateHandle`, `CBufferLoadLegacy`, `WaveActiveOp`.
- Configuration content: encodes opcode numbers, docs, argument/result types, overload sets by DXIL version, legal stages by version, and function attributes.
- Integration role: drives generation of `DXILOperation.inc`, which feeds opcode enums, builders, attribute lookup, overload validation, and lowering tables in C++.
- Dependencies: includes `llvm/IR/Intrinsics.td` and maps many DXIL ops from LLVM intrinsics.
- Risks/study notes: this file is protocol-defining; mistakes change generated enums/signatures/validation globally. The visible subset includes sentinel/removed-stage handling and many version-gated overload/stage rules.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILCBufferAccess.cpp`
- Purpose: rewrites cbuffer member globals into `dx_resource_getpointer` accesses through the resource handle global.
- Important symbols: `replaceUsersOfGlobal`, `replaceCBufferAccesses`, new-pass `DXILCBufferAccess`, legacy `DXILCBufferAccessLegacy`.
- Dependencies: HLSL cbuffer metadata (`hlsl::CBufferMetadata`), DirectX resource intrinsics, and `convertUsersOfConstantsToInstructions`.
- Integration role: removes frontend-style per-member globals and replaces them with pointer-producing intrinsics plus explicit handle loads, then erases the metadata.
- Behavior details: each use of a member global becomes `load handle` + `dx_resource_getpointer(handle, offset)`, then the original member global is deleted.
- Risks/study notes: code asserts all uses are instruction uses; comments explicitly note constants/metadata are not handled. Offset typing and pointer type preservation depend on the intrinsic’s declared return type.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILCBufferAccess.h`
- Purpose: declaration of the new-pass-manager DXIL cbuffer access rewrite pass.
- Important symbols: `DXILCBufferAccess::run`.
- Integration role: pass pipeline hook for the transformation implemented in the `.cpp`.
- Risks/study notes: only the new PM type is declared here; legacy-pass factory is provided in the `.cpp` file.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILConstants.h`
- Purpose: exposes generated DXIL opcode/class/parameter enums and a compact attribute bit-struct API.
- Important symbols: `enum class OpCode`, `OpCodeClass`, `OpParamType`, `struct Attributes`, plus `operator|` and `operator|=`.
- Dependencies: all enum members and fields come from `DXILOperation.inc`.
- Integration role: shared constants/header used by DXIL builder and likely other lowering/encoding code to avoid hardcoding opcode metadata.
- Risks/study notes: attribute representation is source-generated boolean fields, so adding/removing attributes in TableGen changes this ABI-like header.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILDataScalarization.cpp`
- Purpose: legalizes vector-typed data by rewriting vectors and arrays-of-vectors into arrays/scalars.
- Important symbols: `DataScalarizerVisitor`, `equivalentArrayTypeFromVector`, `createArrayFromVector`, `replaceDynamicInsertElementInst`, `replaceDynamicExtractElementInst`, `transformInitializer`, `findAndReplaceVectors`.
- Transformation scope: rewrites allocas/globals/types, fixes `load`/`store`/`gep` constant expressions, scalarizes dynamic `insertelement` and `extractelement` through temporary allocas, and updates initializers recursively.
- Dependencies: heavy use of IR mutation helpers, `InstVisitor`, and constant replacement utilities.
- Integration role: prepares IR for DXIL constraints that disfavor vector memory/object layouts.
- Risks/study notes: many instruction kinds intentionally return `false` and are not transformed; dynamic vector ops are lowered via allocas and rebuilds, which can be expensive and sensitive to dominance/placement assumptions; global replacement avoids `replaceAllUsesWith` because types change.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILDataScalarization.h`
- Purpose: declaration of the vector-to-array legalization pass.
- Important symbols: `DXILDataScalarization::run`.
- Integration role: new-pass-manager entry for the scalarization implemented in the `.cpp`.
- Risks/study notes: header advertises vectors-to-arrays only; actual implementation also handles arrays of vectors and related globals/GEPs.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILFinalizeLinkage.cpp`
- Purpose: final cleanup pass that internalizes non-exported globals/functions and drops trivially dead functions.
- Important symbols: `finalizeLinkage`, `DXILFinalizeLinkage`, `DXILFinalizeLinkageLegacy`.
- Rules: globals with private linkage or unused externals become `InternalLinkage`; functions that are not intrinsics, not externally visible defaults, and not tagged `"hlsl.shader"` are candidates for internalization.
- Integration role: narrows module visibility before final DXIL packaging/output.
- Risks/study notes: linkage policy is intentionally simple and metadata-driven; dead-function removal happens only after possible internalization.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILFinalizeLinkage.h`
- Purpose: declarations for new and legacy linkage-finalization passes.
- Important symbols: `DXILFinalizeLinkage` and `DXILFinalizeLinkageLegacy`.
- Integration role: pipeline-visible API for the linkage cleanup stage.
- Risks/study notes: comment documents intended policy clearly: only shader entry points and exported functions remain program-visible.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILFlattenArrays.cpp`
- Purpose: flattens multidimensional arrays into one-dimensional arrays and rewrites GEP chains accordingly.
- Important symbols: `DXILFlattenArraysVisitor`, `GEPInfo`, `isMultiDimensionalArray`, `getElementCountAndType`, `visitGetElementPtrInst`, `flattenGlobalArrays`, `transformInitializer`.
- Transformation logic: replaces multidimensional array allocas/globals with flattened arrays, computes cumulative byte offsets for GEP chains with `collectOffset`, then collapses chains into a single GEP into the flattened root.
- Dependencies: `DataLayout`, `GEPOperator`, constant-expression rewriting, and dead-instruction cleanup.
- Integration role: array-shape legalization pass for DirectX backend restrictions and simpler downstream pointer math.
- Risks/study notes: struct-containing GEP chains are intentionally unsupported; flattening assumes element byte size is a power of two when computing indices; constant-expression GEPs are eagerly materialized into instructions.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILFlattenArrays.h`
- Purpose: declaration of the multidimensional-array flattening pass.
- Important symbols: `DXILFlattenArrays::run`.
- Integration role: pass-manager entry for the `.cpp` transformation.
- Risks/study notes: header is minimal; actual implementation also rewrites globals and initializers, not just instruction-level GEPs.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILForwardHandleAccesses.cpp`
- Purpose: forwards resource-handle creation intrinsics through global/stack handle loads, removing redundant loads and stores.
- Important symbols: `forwardHandleAccesses`, `processHandle`, `diagnoseAmbiguousHandle`, `diagnoseHandleNotFound`, `diagnoseUndominatedLoad`, and legacy/new pass wrappers.
- Dependencies: `DominatorTree`, `FindAvailableLoadedValue`, DX resource intrinsics, diagnostics infrastructure.
- Integration role: cleans up handle plumbing produced by earlier lowering, replacing loads of handle globals with the dominating `dx_resource_handlefrombinding` or `...implicitbinding` intrinsic.
- Behavior details: also peeks through stack indirection patterns common at `-O0`, strips lifetime intrinsics around stack copies, and diagnoses ambiguous mappings or undominated replacements instead of silently rewriting.
- Risks/study notes: only specific handle-creation intrinsics are recognized; missing map entries produce diagnostics, not recovery; stack-pattern matching is heuristic.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILForwardHandleAccesses.h`
- Purpose: declaration of the function pass that forwards handle accesses.
- Important symbols: `DXILForwardHandleAccesses::run`.
- Integration role: new-pass-manager API corresponding to the cleanup pass in the `.cpp`.
- Risks/study notes: filename guard omits the final `ES` in `ACCESS`, but is internally consistent.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILIntrinsicExpansion.cpp`
- Purpose: expands LLVM/DX intrinsics that do not map 1:1 onto DXIL opcodes into DXIL-friendly IR sequences.
- Important symbols: `isIntrinsicExpansion`, `expandIntrinsic`, and many helpers such as `expand16BitIsInf/NaN/Finite/Normal`, `expandBufferLoadIntrinsic`, `expandBufferStoreIntrinsic`, `expandMatrixMultiply`, `expandMatrixTranspose`, `expandClampIntrinsic`, `expandCrossIntrinsic`.
- Dependencies: LLVM IR builders, DirectX intrinsics, matrix support, triple DXIL-version queries, numeric constants.
- Integration role: major legalization/lowering stage before DXIL op lowering/encoding; normalizes unsupported intrinsics, older-version fpclass behavior, 64-bit buffer access patterns, math helpers, and matrix ops.
- Version/stage sensitivity: f16 `isinf/isnan/isfinite/isnormal` expansions are only for DXIL < 1.9; raw-buffer 64-bit expansion depends on DXIL version; some buffer operations split/merge 64-bit data through `dx_asdouble`/`dx_splitdouble`.
- Risks/study notes: pass always returns `true` from `expansionIntrinsics` once it iterates, so preserved-analysis reporting is conservative; several helpers call `reportFatalUsageError`/`llvm_unreachable` on unsupported shapes, making upstream IR validity important.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILIntrinsicExpansion.h`
- Purpose: declaration of the intrinsic-expansion pass.
- Important symbols: `DXILIntrinsicExpansion::run`.
- Integration role: new-pass-manager hook for the large legalization pass in the `.cpp`.
- Risks/study notes: scope in header says “intrinsics that don't have DXIL opCodes”; implementation also handles some version-conditional cases for ops that conceptually exist but need fallback lowering.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILLegalizePass.cpp`
- Purpose: function-level DXIL IR legalizer that runs a staged pipeline of small canonicalization fixes.
- Important symbols: `DXILLegalizationPipeline`, stage functions `upcastI8AllocasAndUses`, `fixI8UseChain`, `legalizeGetHighLowi64Bytes`, `legalizeFreeze`, `updateFnegToFsub`, `downcastI64toI32InsertExtractElements`, `legalizeScalarLoadStoreOnArrays`, `resolveUnreachableSwitchDefault`.
- Transformation themes: eliminate illegal/awkward `i8` memory use-chains by widening; replace `freeze` with passthrough; turn `fneg` into `fsub -0.0, x`; normalize extract/insert indices to `i32`; patch array load/store pointers; repair switches whose default goes to `unreachable`.
- Integration role: late cleanup/sanitization before final DXIL emission, operating per function with deterministic stage ordering.
- Dependencies: IR builders, instruction iteration, CFG utilities, and a small replacement-value map carried between legalization callbacks.
- Risks/study notes: many transforms assume patterns such as constant GEP byte offsets or discoverable cast chains; stage ordering matters, especially for `extractelement` rewrites and i8 widening.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILLegalizePass.h`
- Purpose: declaration of the function-level DXIL legalizer pass.
- Important symbols: `DXILLegalizePass::run`.
- Integration role: new-pass-manager entry for the staged legalization pipeline.
- Risks/study notes: header names it “Legalize”; implementation includes both legality fixes and canonicalization/cleanup.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILMemIntrinsics.cpp`
- Purpose: eliminates LLVM memory intrinsics by expanding them into explicit loads/stores suitable for DXIL.
- Important symbols: `expandMemSet`, `expandMemCpy`, `expandMemMove`, `getPointeeType`, `flattenTypes`, `eliminateMemIntrinsics`.
- Dependencies: IR builders, memory intrinsic classes, DX resource pointer intrinsic typing via `dx_resource_getpointer`, `DataLayout`.
- Integration role: removes `memcpy/memset/memmove` intrinsics before final backend stages that expect explicit memory operations.
- Behavior details: `memset` only handles array allocas with constant size; `memcpy` flattens array/struct layouts and copies leaf objects by byte offset; `memmove` is unimplemented and immediately fatal.
- Risks/study notes: code is assert-heavy and assumes constant lengths/non-volatile patterns; pointer-type inference is complex but local, especially for `i8` GEP/ptradd cases.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILMemIntrinsics.h`
- Purpose: declaration of the memory-intrinsic elimination pass.
- Important symbols: `DXILMemIntrinsics::run`.
- Integration role: new-pass-manager interface to the explicit load/store expansion implemented in the `.cpp`.
- Risks/study notes: header is straightforward; actual implementation has narrower supported patterns than the generic description suggests.

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILOpBuilder.cpp`
- Purpose: constructs validated `dx.op.*` function declarations/calls and DXIL helper struct constants/types.
- Important symbols: `DXILOpBuilder`, internal `OverloadKind`, `OpCodeProperty`, `getDXILOpFunctionType`, `getTypeFromOpParamType`, `getDXILAttributes`, `getDXILFnAttributeList`, `tryCreateOp`, `createOp`, `getResRetType`, `getCBufRetType`, `getHandleType`, `getResBind`, `getResProps`.
- Dependencies: generated `DXILOperation.inc`, `DXILConstants.h`, target triple DXIL version/environment, LLVM type system, and attribute builders.
- Validation logic: checks overload legality against versioned masks, validates shader-stage availability, rejects removed ops, constructs canonical `dx.op.<opclass>[.<type>]` names, and injects opcode as argument 0.
- ABI/type role: materializes named struct types like `dx.types.Handle`, `dx.types.ResRet.*`, `dx.types.CBufRet.*`, `dx.types.ResBind`, `dx.types.ResourceProperties`, `dx.types.splitdouble`, `dx.types.i32c`, and `dx.types.Dimensions`.
- Risks/study notes: overload-kind handling for structs is explicitly called a hack; invalid builder use either returns `Error` from `tryCreateOp` or hits `llvm_unreachable` via `createOp`; this file is tightly coupled to `DXIL.td`/`DXILOperation.inc` schema.

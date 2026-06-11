## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenVTables.cpp`
- Purpose: implements CIR-side C++ virtual table, VTT, and thunk emission. It maps Clang AST `VTableLayout`/`VTTBuilder` results into CIR globals, attributes, and helper thunks.
- Important symbols: `CIRGenVTables`, `CIRGenModule::getAddrOfThunk`, `setThunkProperties`, `getVTableType`, `isVTableExternal`, `generateClassData`, `createVTableInitializer`, `generateConstructionVTable`, `emitVTTDefinition`, `performReturnAdjustment`, `CIRGenFunction::{startThunk, emitCallAndReturnForThunk, emitMustTailThunk, generateThunk}`, `maybeEmitThunk`, `emitDeferredVTables`, `emitVTablesOpportunistically`.
- Core behavior: vtables are represented as anonymous CIR record types whose fields are arrays of `u8*`-like components; entries become `ConstPtrAttr` or `GlobalViewAttr`. VTT emission builds arrays of address-point references into regular or construction vtables. Thunk emission supports `this` adjustment and optional return adjustment, with a musttail path for variadics/unprototyped cases.
- Dependencies: `CIRGenModule`, `CIRGenCXXABI`, `CIRGenTypes`, MLIR/CIR ops and attrs, Clang `VTableBuilder`, `VTTBuilder`, `ItaniumMangleContext`, `ThunkInfo`, `GlobalDecl`.
- Integration role: this is the ABI-facing bridge between Clang’s C++ object model analysis and CIR global/function generation. `CIRGenerator::HandleVTable` ultimately routes here through `CIRGenModule`.
- Configuration and policy: linkage selection depends on target ABI, key functions, template specialization kind, DLL import/export attrs, optimization level, and `canSpeculativelyEmitVTable`. Opportunistic emission is optimization-gated.
- Risks: many `MissingFeatures` asserts mark incomplete support areas: relative vtables, debug info, CUDA/pointer auth/apple-kext/objective-C lifetime, varargs thunk cloning, unprototyped thunk support, metadata. Behavior is therefore correct only for the implemented subset. There is also substantial ABI-conditional branching, so small mistakes here would produce link or dispatch bugs.
- Study notes: start with `getVTableComponent` and `createVTableInitializer` to understand data representation, then `getVTableLinkage`/`isVTableExternal` for emission policy, then `maybeEmitThunk` and `emitCallAndReturnForThunk` for control-flow and ABI adjustments.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenVTables.h`
- Purpose: declares the vtable/VTT/thunk emission API used by CIR codegen.
- Important symbols: `CIRGenVTables`, cached `vtContext`, `subVTTIndicies`, `secondaryVirtualPointerIndices`, `pureVirtualFn`, `deletedVirtualFn`, plus APIs such as `createVTableInitializer`, `generateConstructionVTable`, `getAddrOfVTT`, `emitVTTDefinition`, `emitThunks`, `maybeEmitThunk`, `generateClassData`, `isVTableExternal`, `getVTableType`.
- Dependencies: Clang AST types (`GlobalDecl`, `VTableLayout`, `BaseSubobject`, `CXXRecordDecl`), CIR dialect types (`cir::GlobalOp`, `cir::FuncOp`, `cir::RecordType`), MLIR `Type`/`Attribute`.
- Integration role: central façade for all CIR vtable work; `CIRGenModule` owns/uses it and the CXX ABI layer calls into it for concrete emission.
- Risks: the header exposes Itanium-specific helpers directly via `getItaniumVTableContext`, so abstraction is intentionally ABI-skewed. Cache maps are stateful and depend on stable AST identities.
- Study notes: read this before the `.cpp` to map the responsibilities: component emission, construction vtables, VTT indexing, thunk emission, and top-level class-data generation.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenValue.h`
- Purpose: defines lightweight CIR codegen value wrappers for evaluated expressions and storage locations: `RValue`, `LValue`, and `AggValueSlot`.
- Important symbols: `RValue` flavors (`Scalar`, `Complex`, `Aggregate`), `AlignmentSource`, `LValueBaseInfo`, `LValue` variants (`Simple`, `VectorElt`, `BitField`, `ExtVectorElt`, `GlobalReg`, `MatrixElt`, `MatrixRow`), and `AggValueSlot` state bits (`destructed`, `zeroed`, `aliased`, `overlap`).
- Core behavior: `RValue` wraps either an SSA value or aggregate `Address`; `LValue` tracks address, element type, qualifiers, alignment, and special access modes; `AggValueSlot` describes a destination slot for aggregate construction/calls.
- Dependencies: `Address`, AST `QualType`/`Qualifiers`/`CharUnits`, `CIRGenRecordLayout`, MLIR `Value`, and `CIRGenBitFieldInfo`.
- Integration role: these types are the common currency across expression emission, call lowering, aggregate construction, and thunk return handling.
- Risks: union-backed storage and manual flavor tracking make misuse easy if invariants are violated. Several areas remain NYI via `MissingFeatures`, including richer aggregate-slot semantics, ObjC GC, known-non-null addresses.
- Study notes: treat this as foundational infrastructure. `LValue::makeAddr`, `makeVectorElt`, `makeBitfield`, and `AggValueSlot::forAddr/forLValue` are the constructors most relevant to later codegen paths.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenerator.cpp`
- Purpose: top-level AST consumer entry for building CIR from Clang ASTs.
- Important symbols: `CIRGenerator::{Initialize, verifyModule, getModule, HandleTopLevelDecl, HandleTranslationUnit, HandleInlineFunctionDefinition, emitDeferredDecls, HandleTagDeclDefinition, HandleCXXStaticMemberVarInstantiation, HandleOpenACCRoutineReference, CompleteTentativeDefinition, HandleVTable}` and helper `setMLIRDataLayout`.
- Core behavior: creates an `MLIRContext`, loads CIR/OpenACC/OpenMP-related dialects and extensions, constructs `CIRGenModule`, sets the module data layout from target info, forwards AST callbacks into `CIRGenModule`, and defers some inline member emission until linkage is known.
- Dependencies: `CIRGenModule`, MLIR dialect registration APIs, Clang AST callback types, LLVM `DataLayout`.
- Integration role: this is the front door between Clang semantic analysis and the CIR codegen subsystem. It owns the MLIR context/module lifecycle.
- Risks: many callbacks short-circuit on diagnostics, and several branches are explicit NYI for MS ABI and OpenMP declarations. Deferred inline emission implies ordering sensitivity.
- Study notes: start here for overall flow. `Initialize` shows dialect/module setup; `HandleTopLevelDecl` and `HandleVTable` show how AST events reach lower codegen layers.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CMakeLists.txt`
- Purpose: defines the `clangCIR` library build for CIR codegen.
- Important configuration: source list includes broad codegen coverage plus target-specific files; link components are `Core` and `Support`; dependencies include `MLIRCIR`, generated CIR op interfaces, OpenACC/OpenMP support libs, and LLVM IR import support.
- Dependencies: Clang AST/Basic/Lex libraries and global `MLIR_DIALECT_LIBS`.
- Integration role: build-time manifest for the CIR codegen subsystem. Presence of `CIRGenVTables.cpp`, `TargetInfo.cpp`, and target files shows they are part of the main `clangCIR` library, not optional plugins.
- Risks: missing a source here silently drops functionality from the library; reliance on `${dialect_libs}` means dialect registration/build graph must stay consistent with MLIR globals.
- Study notes: useful for scoping subsystem boundaries and discovering adjacent implementation files.

## `sources/llvm-project/clang/lib/CIR/CodeGen/EHScopeStack.h`
- Purpose: declares the cleanup/exception-scope stack abstraction used by CIR function codegen.
- Important symbols: `CleanupKind`, `EHScopeStack`, `stable_iterator`, nested polymorphic `Cleanup` base class and `Cleanup::Flags`, stack APIs like `pushCleanup`, `pushCleanupWithExtra`, `pushCopyOfCleanup`, `popCleanup`, `requiresCatchOrCleanup`, `stable_begin/end`, `find`.
- Core behavior: maintains a custom-allocated scope stack with stable depth references, separately tracking innermost normal cleanup and EH scope. Cleanups are POD-like polymorphic objects whose `emit` is invoked later.
- Dependencies: `CIRGenFunction`, CIR dialect include, LLVM `SmallVector`, `std::memcpy`.
- Integration role: core infrastructure for `CIRGenCleanup.cpp` and any code path needing deferred destruction or unwinding semantics.
- Risks: manual buffer management and POD-like cleanup-copying are delicate. Correctness depends on size/alignment discipline and on the “vtable pointer copied by memcpy” assumption stated in comments.
- Study notes: the header exposes interface and invariants but not iteration/storage details. Read alongside `CIRGenCleanup.cpp/.h` for actual stack layout and cleanup execution order.

## `sources/llvm-project/clang/lib/CIR/CodeGen/TargetInfo.cpp`
- Purpose: implements target-specific CIR codegen helpers and factory functions for ABI/target behavior.
- Important symbols: `isEmptyRecordForLayout`, `isEmptyFieldForLayout`, target classes `AMDGPUTargetCIRGenInfo`, `X8664TargetCIRGenInfo`, `NVPTXTargetCIRGenInfo`, and factories `createAMDGPUTargetCIRGenInfo`, `createNVPTXTargetCIRGenInfo`, `createX8664TargetCIRGenInfo`.
- Core behavior: provides record-emptiness checks for layout decisions; AMDGPU overrides global address space choice, alloca address space, and protected visibility handling; NVPTX sets kernel-related attributes/calling conventions for CUDA/OpenCL device functions; x86_64 currently inherits defaults.
- Dependencies: `ABIInfo`, `CIRGenFunction`, `CIRGenModule`, MLIR ptr memory-space interface, Clang address-space and attribute machinery, CIR attrs/dialect.
- Integration role: target customization layer used by the generic codegen pipeline to apply ABI and backend-specific conventions without scattering target conditionals everywhere.
- Risks: several device-specific metadata/parameter-attribute branches are NYI. Address-space logic is intentionally restricted to “address space agnostic languages only” in some paths, so misuse outside those assumptions would be incorrect.
- Study notes: compare this with `TargetInfo.h` first, then inspect AMDGPU/NVPTX overrides to see what the generic layer expects targets to customize.

## `sources/llvm-project/clang/lib/CIR/CodeGen/TargetInfo.h`
- Purpose: declares the target abstraction used by CIR codegen for ABI queries, address spaces, and target-specific global/function attributes.
- Important symbols: `TargetCIRGenInfo`, `ABIInfo`, helpers `isEmptyFieldForLayout` / `isEmptyRecordForLayout`, virtual hooks `supportsLibCall`, `getGlobalVarAddressSpace`, `getCIRAllocaAddressSpace`, `isNoProtoCallVariadic`, `setTargetAttributes`, `isScalarizableAsmOperand`, `adjustInlineAsmType`, and factory declarations for AMDGPU/X8664/NVPTX/SPIRV.
- Dependencies: `ABIInfo.h`, `CIRGenTypes.h`, MLIR memory-space interfaces, CIR attrs/ops enums, Clang address-space types.
- Integration role: common contract between generic CIR codegen and per-target implementations in `TargetInfo.cpp` and `Targets/*.cpp`.
- Risks: much behavior defaults to conservative no-op implementations, so unsupported targets may compile but miss required ABI metadata unless factory selection is correct elsewhere.
- Study notes: this file defines the extension points. The comments on `isNoProtoCallVariadic` are especially useful for understanding ABI-sensitive call lowering constraints.

## `sources/llvm-project/clang/lib/CIR/CodeGen/Targets/AMDGPU.cpp`
- Purpose: AMDGPU-specific function/global attribute emission for CIR.
- Important symbols: `requiresAMDGPUProtectedVisibility`, `setAMDGPUTargetFunctionAttributes`, and helpers for flat work-group size, waves-per-EU, SGPR/VGPR counts, max workgroups, cluster dims, IEEE mode, and waitcnt profiling.
- Core behavior: maps Clang/HIP/OpenCL/CUDA attributes and codegen options into string-valued CIR function attrs such as `cir.amdgpu-flat-work-group-size`, `cir.amdgpu-waves-per-eu`, `cir.amdgpu-num-sgpr`, and sets calling convention `AMDGPUKernel` for HIP kernels.
- Dependencies: `CIRGenModule`, `TargetInfo.h`, Clang attribute/decl/target APIs, CIR dialect, LLVM string/raw_ostream utilities.
- Integration role: invoked from AMDGPU target info hooks to attach backend-relevant metadata to CIR functions/globals before lowering.
- Risks: attributes are encoded as ad hoc string attrs, so consumers must agree exactly on spelling/format. This file assumes prior semantic validation of attribute expressions and uses `EvaluateKnownConstInt` directly.
- Study notes: useful when tracing how user-facing kernel attributes become CIR-level metadata. `requiresAMDGPUProtectedVisibility` also affects symbol visibility policy for GPU entities.

## `sources/llvm-project/clang/lib/CIR/CodeGen/Targets/SPIRV.cpp`
- Purpose: minimal SPIR-V target specialization for CIR.
- Important symbols: `SPIRVABIInfo`, `SPIRVTargetCIRGenInfo`, `createSPIRVTargetCIRGenInfo`.
- Core behavior: if emitting OpenCL and the function’s `DeviceKernelAttr` uses OpenCL spelling, sets the CIR calling convention to `SpirKernel`; skips declarations.
- Dependencies: `CIRGenModule`, `TargetInfo.h`, Clang attributes/decls, CIR dialect.
- Integration role: per-target hook used to mark SPIR-V/OpenCL kernels correctly for later lowering.
- Risks: implementation is intentionally narrow; only kernel calling-convention tagging is visible here. Any additional SPIR-V ABI requirements must live elsewhere or are not yet implemented.
- Study notes: contrast with AMDGPU/NVPTX support to gauge current SPIR-V maturity in CIR codegen.

## `sources/llvm-project/clang/lib/CIR/Dialect/CMakeLists.txt`
- Purpose: defines CIR dialect subdirectories built under `clang/lib/CIR/Dialect`.
- Important configuration: adds `IR`, `OpenACC`, `OpenMP`, and `Transforms`.
- Integration role: high-level build partitioning for the CIR dialect stack. Confirms that core IR, accelerator extensions, and transforms are separate components.
- Risks: purely structural, but missing a subdirectory here would exclude a whole dialect area from the build.
- Study notes: useful as a roadmap when navigating dialect implementation rather than for runtime behavior.

## `sources/llvm-project/clang/lib/CIR/Dialect/IR/CIRAttrs.cpp`
- Purpose: implements CIR dialect attribute parsing, printing, verification, and selected utility lookup.
- Important symbols: parsers/printers for record members, integer/float literals, address spaces, constant pointers; verifiers for `ConstRecordAttr`, `OptInfoAttr`, `IntAttr`, `FPAttr`, `CmpThreeWayInfoAttr`, `ConstComplexAttr`, `DataMemberAttr`, `MethodAttr`, `ConstArrayAttr`, `ConstVectorAttr`, `VTableAttr`, `DynamicCastInfoAttr`; utility `getRecordLayout`; `CIRDialect::registerAttributes`.
- Core behavior: enforces structural invariants on CIR attrs, including strong typing of record/array/vector constants, method-pointer encoding rules, and vtable contents restricted to `ConstPtrAttr`/`GlobalViewAttr`. Also provides assembly syntax for attrs with custom formats.
- Dependencies: MLIR dialect implementation/parsing APIs, ptr memory-space interfaces, CIR dialect/type interfaces, generated attr defs, LLVM `TypeSwitch`.
- Integration role: foundational for textual IR round-tripping and for correctness checks on constant/global metadata built by codegen, especially vtables and member pointers.
- Risks: many `LangAddressSpaceAttr`/`TargetAddressSpaceAttr` memory-space interface methods are NYI and currently `llvm_unreachable`, so consumers must avoid triggering them. Parser/verification logic is central and mistakes would corrupt IR invariants globally.
- Study notes: the `VTableAttr` verifier is directly relevant to `CIRGenVTables.cpp`; `ConstArrayAttr` and `ConstRecordAttr` explain how vtable initializers are represented.

## `sources/llvm-project/clang/lib/CIR/Dialect/IR/CIRDataLayout.cpp`
- Purpose: implements CIR’s wrapper over MLIR data layout queries.
- Important symbols: `CIRDataLayout::CIRDataLayout`, `reset`, `getAlignment`, `getTypeSizeInBits`.
- Core behavior: reads endianness and program address space from the module’s data layout spec, delegates ABI/preferred alignment and size queries to MLIR `DataLayout`, and special-cases CIR `RecordType` sizing through its own helper.
- Dependencies: `CIRDataLayout.h`, `CIRTypes.h`, MLIR `DataLayoutSpecInterface`, CIR `MissingFeatures`.
- Integration role: provides size/alignment facts used by codegen and type lowering; `CIRGenerator::Initialize` sets the module’s layout, after which this class becomes the query interface.
- Risks: address-space-sensitive layout is explicitly unsupported; comments note incomplete handling for unions and reliance on CIR/MLIR layout agreement. Any target with nontrivial address-space layout rules is a likely pressure point.
- Study notes: pair this with the module data-layout setup in `CIRGenerator.cpp` and with code such as vtable/global alignment computation in `CIRGenVTables.cpp`.

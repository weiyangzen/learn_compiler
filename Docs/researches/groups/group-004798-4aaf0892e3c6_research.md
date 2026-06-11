## `sources/llvm-project/clang/include/clang/Basic/riscv_vector.td`
- Purpose: master TableGen catalogue for Clang’s RISC-V Vector builtins, covering loads/stores, segmented ops, integer/floating arithmetic, reductions, masks, conversions, reinterpretation helpers, and extension-specific instructions.
- Important symbols/config: `TypeList`, `EEWList`, `NFList`, `IsFloat`, tuple helpers (`PVString`, `VString`, `FixedVString`), many `multiclass` templates (`RVVVLEBuiltin`, `RVVIndexedLoad`, `RVVUnitStridedSegLoadTuple`, pseudo builtin families). File-scoped `let` blocks control `UnMaskedPolicyScheme`, `MaskedPolicyScheme`, `HasMaskedOffOperand`, `RequiredFeatures`, `Log2LMUL`, `SupportOverloading`, `ManualCodegen`.
- Dependencies: directly includes `riscv_vector_common.td` and relies on its `RVVBuiltin` family plus common builtin-set templates. Many definitions are coupled to C++ codegen entry points via `ManualCodegen` callbacks such as `emitRVVVLEFFBuiltin`, `emitRVVFloatingConvBuiltin`, `emitRVVCreateBuiltin`.
- Integration role: this is the declarative source for generated builtin declarations, overloaded API names, header macros (`__riscv_vlenb`, `__riscv_vsetvl_*`, `__RISCV_VXRM`, `__RISCV_FRM`), and intrinsic mapping (`IRName`/`MaskedIRName`) used by Clang RVV frontend/codegen.
- Risks: very high combinatorial surface area; policy/overload naming collisions are handled ad hoc in places; feature gating (`zvfh`, `zvfbfa`, `zvfofp8min`, crypto/vector extensions) is easy to mis-specify; manual codegen hooks mean TableGen and C++ lowering must stay lockstep. Several special cases rely on poison passthrough insertion, so policy mistakes can silently change semantics.
- Study notes: read this by instruction family, not top-to-bottom. Track `let` scope carefully, because one scope can alter masking/policy semantics for hundreds of generated builtins.

## `sources/llvm-project/clang/include/clang/Basic/riscv_vector_common.td`
- Purpose: shared RVV builtin DSL and template library used by `riscv_vector.td`.
- Important symbols/config: `PolicyScheme` (`NonePolicy`, `HasPassthruOperand`, `HasPolicyOperand`), core `RVVBuiltin` record fields (`Suffix`, `Prototype`, `Log2LMUL`, `IntrinsicTypes`, `RequiredFeatures`, `HasFRMRoundModeOp`, `IsTuple`), and the large family of auto-codegen templates like `RVVOutBuiltinSet`, `RVVFloatingBinBuiltinSet`, `RVVWidenBuiltinSet`, reduction/shift/ternary helpers.
- Dependencies: pure TableGen/MLIR-style declarative infrastructure; later C++ generators must understand its type-transformer language and emitted metadata. It references `NAME` heavily, so generated symbol spelling depends on where templates are instantiated.
- Integration role: defines the naming, prototype, intrinsic-type selection, and policy model for all RVV builtin generation. The long leading comment is effectively the specification for the compact suffix/prototype encoding.
- Risks: semantics are encoded in terse transformer strings (`"UvUwzu"`, `"SvvSv"`, etc.); a one-character change can alter ABI, overload set, or intrinsic signature. `Log2LMUL` constraints silently prune illegal types, which can mask coverage gaps.
- Study notes: the most important content is the comment block explaining type transformers and the `RVVBuiltin` fields. Once that model is clear, the rest of the file is mostly reusable pattern libraries.

## `sources/llvm-project/clang/include/clang/CIR/ABIArgInfo.h`
- Purpose: minimal CIR-side representation of ABI lowering decisions for function arguments/returns.
- Important symbols/config: `cir::ABIArgInfo`, `Kind` enum with only `Direct` and `Ignore`, `typeData` for coerced type, `DirectAttrInfo { offset, align }`, factories `getDirect()` and `getIgnore()`.
- Dependencies: MLIR types (`mlir::Type`) and `clang/CIR/MissingFeatures.h`. Many query methods are stubbed behind `assert(!cir::MissingFeatures::abiArgInfo())`.
- Integration role: shared ABI metadata object for CIRGen and later passes when deciding how a source-level argument is represented in CIR.
- Risks: implementation is intentionally incomplete; methods like `isIndirect`, `isExtend`, and `canHaveCoerceToType` assert on missing-feature paths. Consumers must not assume parity with Clang CodeGen’s richer ABIArgInfo yet.
- Study notes: treat this as scaffolding for upstreaming. Current safe, implemented behavior is essentially “direct with optional coercion type” or “ignore”.

## `sources/llvm-project/clang/include/clang/CIR/CIRGenerator.h`
- Purpose: ASTConsumer entry point that drives CIR generation from Clang ASTs.
- Important symbols/config: `cir::CIRGenerator`, `HandlingTopLevelDeclRAII`, `mlirContext`, `cgm` (`clang::CIRGen::CIRGenModule`), deferred queue `deferredInlineMemberFuncDefs`, lifecycle hooks like `Initialize`, `HandleTopLevelDecl`, `HandleTranslationUnit`, `HandleTagDeclDefinition`, `emitDeferredDecls()`.
- Dependencies: Clang AST consumer APIs, `CodeGenOptions`, diagnostics, VFS for debug info, MLIR context/module types.
- Integration role: bridges Clang parsing/sema with CIR module construction, including deferred emission and translation-unit finalization.
- Risks: re-entrancy/deferred-emission ordering is central. `HandlingTopLevelDeclRAII` guards nested emission and flushes deferred decls only at outermost scope, so misuse can reorder emitted declarations or miss deferred flushes.
- Study notes: follow the deferred-declaration workflow first; that is the main control-flow nuance exposed in this header.

## `sources/llvm-project/clang/include/clang/CIR/CIRToCIRPasses.h`
- Purpose: declares the top-level pass pipeline entry for CIR-to-CIR transformations.
- Important symbols/config: `runCIRToCIRPasses(...)` with toggles `enableVerifier`, `enableIdiomRecognizer`, `enableCIRSimplify`.
- Dependencies: MLIR pass infrastructure plus `clang::ASTContext`.
- Integration role: one public function for cleanup/preparation/optimization passes over a CIR module before later lowering stages.
- Risks: the interface exposes pass toggles but not pipeline shape, so behavior is centralized elsewhere. Callers need to know which flags are safe in which build/debug contexts.
- Study notes: useful as the external contract only; real pass contents and ordering are not visible here.

## `sources/llvm-project/clang/include/clang/CIR/CMakeLists.txt`
- Purpose: include-path and subdirectory setup for CIR public headers/build generation.
- Important symbols/config: `MLIR_INCLUDE_DIR`, `MLIR_TABLEGEN_OUTPUT_DIR`, `include_directories(...)`, `add_subdirectory(Dialect)`, `add_subdirectory(Interfaces)`.
- Dependencies: LLVM/MLIR source tree layout and generated TableGen headers in the build tree.
- Integration role: ensures CIR headers can include both MLIR sources and generated MLIR/CIR headers during the Clang build.
- Risks: uses directory-wide `include_directories`, so include path behavior is broad and legacy-style. Paths assume in-tree LLVM/MLIR layout.
- Study notes: this is build plumbing, not feature logic.

## `sources/llvm-project/clang/include/clang/CIR/Dialect/Builder/CIRBaseBuilder.h`
- Purpose: high-level builder convenience layer on top of `mlir::OpBuilder` for constructing CIR ops, attrs, and types.
- Important symbols/config: `OverflowBehavior` bitflags and helpers, `CIRBaseBuilderTy`, large utility surface for constants, zero-init attrs, loads/stores, allocas, globals, calls, casts, loops, vector ops, arithmetic, alignment helpers, method-pointer lowering (`createGetMethod`), and null/dummy values.
- Dependencies: CIR dialect ops/types/attrs, Clang `CharUnits` and address spaces, MLIR builder/types/ptr memory-space interfaces, LLVM APInt/align helpers, `MissingFeatures` guards.
- Integration role: this is the ergonomic construction API likely used throughout CIRGen and lowering passes instead of directly instantiating CIR ops.
- Risks: many helpers embed semantic repair or coercion, e.g. `createStore` bitcasts destination pointers when pointee types differ, `createFlagLoad`/`Store` force bool pointees, null helpers assert on unfinished features. That makes it powerful but easy to misuse if callers expect stricter typing.
- Study notes: the file is best understood in clusters: constants/attrs, memory, calls, casts, arithmetic, and layout helpers. `getZeroInitAttr` and `createGetMethod` are especially central because they encode nontrivial type semantics.

## `sources/llvm-project/clang/include/clang/CIR/Dialect/CMakeLists.txt`
- Purpose: build rules for CIR dialect docs and pass TableGen outputs.
- Important symbols/config: custom `add_clang_mlir_doc(...)` workaround, `add_custom_target(clang-cir-doc)`, `add_subdirectory(IR)`, `mlir_tablegen(Passes*.inc ...)`, `add_public_tablegen_target(MLIRCIRPassIncGen)`.
- Dependencies: MLIR tablegen tooling and Clang/MLIR build-tree conventions (`CLANG_BINARY_DIR`, `MLIR_MAIN_SRC_DIR`, `MLIR_INCLUDE_DIR`).
- Integration role: generates CIR dialect/pass documentation and pass declaration/C API include fragments used by the build.
- Risks: custom doc-generation function exists because stock MLIR helper assumptions do not fit CIR’s directory layout; that makes build behavior more bespoke and easier to break during refactors.
- Study notes: if generated pass headers seem missing, this file is the first build source to inspect.

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRAttrConstraints.td`
- Purpose: TableGen attribute constraint definitions reused by CIR attr/op declarations.
- Important symbols/config: `CIR_IsAttrPred`, `CIR_AttrConstraint`, concrete constraints like `CIR_AnyIntAttr`, `CIR_AnyFPAttr`, `CIR_AnyGlobalViewAttr`, `CIR_TryHandlerAttr`, and typed array constraints like `CIR_IntArrayAttr`.
- Dependencies: MLIR `CommonAttrConstraints.td` plus CIR attribute class names.
- Integration role: centralizes reusable verifier/type constraints for generated attr/op definitions in CIR TableGen files.
- Risks: these constraints are name-based and must track actual generated C++ attr classes exactly. Mismatches surface as generated-code or verification issues later.
- Study notes: small but foundational; useful when reading `CIRAttrs.td` or op definitions that refer to named attr constraints instead of raw predicates.

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRAttrs.h`
- Purpose: public C++ declaration header for generated CIR attribute classes.
- Important symbols/config: forward declarations of Clang AST nodes and CIR types, includes for memory-space interfaces and CIR enum/type interfaces, `#define GET_ATTRDEF_CLASSES` inclusion of `CIROpsAttributes.h.inc`.
- Dependencies: generated TableGen output and the CIR interface/type headers it references.
- Integration role: stable include point for code that needs concrete CIR attribute classes without pulling `.td` sources directly.
- Risks: almost entirely generated-header plumbing; breakage usually comes from stale/generated files or mismatched includes, not handwritten logic here.
- Study notes: use this as the C++ API surface corresponding to `CIRAttrs.td`.

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRAttrs.td`
- Purpose: the main TableGen specification for CIR dialect attributes, including constants, ABI metadata, C++ metadata, address spaces, RTTI/vtables, annotations, and AST wrappers.
- Important symbols/config: base classes `CIR_Attr`, `CIR_ValueLikeAttr`, `CIR_TypedAttr`, `CIR_UnitAttr`; core attrs like `CIR_BoolAttr`, `CIR_IntAttr`, `CIR_FPAttr`, `CIR_ConstArrayAttr`, `CIR_GlobalViewAttr`, `CIR_MethodAttr`, `CIR_RecordLayoutAttr`, `CIR_DynamicCastInfoAttr`, `CIR_LangAddressSpaceAttr`, `CIR_TypeInfoAttr`, `CIR_CXX*Attr`, `CIR_BitfieldInfoAttr`, `CIR_AnnotationAttr`. Several attrs enable verifiers, custom assembly, or `hasAttrToValueLowering`.
- Dependencies: MLIR builtin/ptr attribute interfaces, CIR dialect/enums/constraints, AST attribute interfaces, and included `CIRCUDAAttrs.td`.
- Integration role: primary schema for generated CIR attribute classes, parsers/printers, verification hooks, and some lowering-dispatch metadata used by DirectToLLVM.
- Risks: this file mixes many domains: IR constants, ABI metadata, frontend-origin AST wrappers, target/CUDA metadata, and C++ ABI constructs. Incorrect `canHaveIllegalCXXABIType` or `hasAttrToValueLowering` settings could break lowering legality or bypass required transforms. Custom assembly attrs require matching handwritten parser/printer code.
- Study notes: read the base classes first, then group attrs by role: constant/value attrs, C++ ABI attrs, address-space attrs, module/function metadata, AST wrappers.

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRCUDAAttrs.td`
- Purpose: CUDA-specific CIR attribute declarations.
- Important symbols/config: `CIR_CUDAKernelNameAttr`, `CUDAExternallyInitializedAttr`, `CIR_CUDABinaryHandleAttr`.
- Dependencies: CIR attribute base classes from the including file.
- Integration role: records host/device linkage metadata needed for CUDA stub generation, externally initialized globals, and module-level fatbinary handling.
- Risks: these attrs preserve cross-compilation metadata rather than semantics in CIR itself; if omitted or attached incorrectly, later CUDA runtime registration/lowering would lose the connection between host stubs and device binaries.
- Study notes: small, targeted extension file; all three attrs are about preserving CUDA runtime plumbing.

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRDataLayout.h`
- Purpose: LLVM-like convenience wrapper over MLIR DLTI/data-layout queries for CIR types.
- Important symbols/config: `cir::CIRDataLayout`, cached `bigEndian`, `programAddrSpace`, public `mlir::DataLayout layout`, size/alignment helpers (`getABITypeAlign`, `getTypeStoreSize`, `getTypeAllocSize`, `getTypeSizeInBits`, `getIntPtrType`, `typeSizeEqualsStoreSize`).
- Dependencies: MLIR DLTI/data-layout APIs, `mlir::ModuleOp`, and CIR types.
- Integration role: allows CIR codegen/lowering code to ask familiar LLVM-style layout questions while running on CIR/MLIR types.
- Risks: comments explicitly say this is minimal and growing; callers expecting full LLVM DataLayout parity may hit missing behavior. Correctness depends on `reset()` interpreting module layout specs accurately.
- Study notes: this is an adapter layer, not the authoritative layout engine. Use it when porting LLVM-style logic into CIR.

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRDialect.h`
- Purpose: top-level public C++ header for the CIR dialect and generated op classes.
- Important symbols/config: helper declarations `buildTerminatedBody(...)`, `getRecordLayout(...)`; includes for CIR attrs/types/interfaces; generated inclusions `CIROpsDialect.h.inc` and `CIROps.h.inc`; global aliases `BuilderCallbackRef` and `BuilderOpStateCallbackRef`.
- Dependencies: MLIR dialect/op/interface headers plus CIR-generated attrs/types/ops.
- Integration role: canonical include for code manipulating CIR ops and dialect services.
- Risks: `getRecordLayout` asserts if module metadata is missing, so consumers rely on module-level `cir.record_layouts` being populated correctly.
- Study notes: lightweight facade; most behavior is generated or implemented elsewhere.

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRDialect.td`
- Purpose: TableGen declaration of the CIR dialect itself.
- Important symbols/config: dialect name `cir`, summary/namespace, `useDefaultAttributePrinterParser = 1`, `hasConstantMaterializer = 1`, and a long `extraClassDeclaration` listing canonical attribute-name strings (`cir.lang`, `cir.opt_info`, `cir.record_layouts`, CUDA/AMDGPU names, call/result/arg attrs, etc.) plus `registerAttributes`, `registerTypes`, `parseType`, `printType`.
- Dependencies: MLIR `OpBase.td`.
- Integration role: defines dialect identity and the generated dialect class contract, including constant materialization support used by canonicalization/folding.
- Risks: attribute-name strings are effectively part of the ABI between handwritten code, generated ops, and textual IR; renaming any of them is broad-impact.
- Study notes: the `extraClassDeclaration` is the practical reference for well-known CIR module/function attribute keys.

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIREnumAttr.td`
- Purpose: shared enum-attribute base classes and CIR language address-space enum definitions.
- Important symbols/config: `CIR_I32EnumAttr`, `CIR_I64EnumAttr`, `CIR_EnumAttr`, `CIR_DefaultValuedEnumParameter`, and `CIR_LangAddressSpace` enum cases (`Default`, `OffloadPrivate`, `OffloadLocal`, `OffloadGlobal`, `OffloadConstant`, `OffloadGeneric`).
- Dependencies: MLIR `EnumAttr.td` and `CIRDialect.td`.
- Integration role: standardizes how CIR enum attrs are declared and printed across the dialect, and provides the semantic address-space enum consumed by `CIR_LangAddressSpaceAttr`.
- Risks: enum values become serialized IR spellings and C++ enum cases simultaneously, so changes affect parsing, printing, and lowering.
- Study notes: small but foundational; it explains why later CIR enum attrs use a uniform `cir` namespace and `<value>` assembly style.

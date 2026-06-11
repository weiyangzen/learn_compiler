## `sources/llvm-project/clang/lib/CodeGen/MicrosoftCXXABI.cpp`
- Purpose: `MicrosoftCXXABI` is Clang’s MSVC C++ ABI implementation for IR generation. It centralizes Microsoft-specific codegen for constructors/destructors, vftables/vbtables, RTTI, EH, member pointers, TLS/static guards, and array cookies.
- Important symbols/configuration: `MicrosoftCXXABI` overrides most `CGCXXABI` hooks; key caches are `VFTablesMap`, `VTablesMap`, `VBTablesMap`, RTTI type caches, and guard-variable maps. Runtime entrypoints include `_purecall`, `_CxxThrowException`, `__RTtypeid`, `__RTDynamicCast`, `__RTCastToVoid`, `__tlregdtor`, `__dyn_tls_on_demand_init`, `_Init_thread_*`.
- Integration role: it is the ABI policy object used by `CodeGenModule`/`CodeGenFunction` when targeting the Microsoft C++ ABI. It translates AST layout and semantic rules into LLVM globals, thunks, implicit parameters, calls, COMDAT/linkage choices, and metadata.
- Dependencies: heavily tied to `ASTRecordLayout`, `MicrosoftVTableContext`, `CodeGenVTables`, `CodeGenTypes`, `TargetInfo`, and LLVM IR builders/types/globals. EH and RTTI emission depend on mangling and MSVC runtime structure layouts.
- Key implementation areas: return/argument ABI (`getRecordArgABI`, `classifyReturnType`); constructor/destructor variants and implicit params; virtual dispatch `this` adjustment; vftable/vbtable definition and metadata; MS RTTI graph building (`TypeDescriptor`, `BaseClassDescriptor`, `ClassHierarchyDescriptor`, `CompleteObjectLocator`); member-pointer encoding/conversion/comparison; dynamic TLS and guarded static init; array cookie policy.
- Risks: many behaviors are target/version-sensitive and guarded by `TargetInfo`/`LangOpts`; several comments note known incompatibilities or TODOs, especially exact `dynamic_cast`, some arch-specific ABI cases, and subtle constructor/destructor/linkage rules. The file mixes semantic lowering with linker/runtime naming, so small changes can silently break ABI compatibility.
- Study notes: follow the file by subsystem, not top-to-bottom. Start with structor ABI and `adjustThisArgumentForVirtualFunctionCall`, then vftables/vbtables, then RTTI/EH, then member pointers. The helper types and caches explain most of the file’s shape.

## `sources/llvm-project/clang/lib/CodeGen/ModuleBuilder.cpp`
- Purpose: `CodeGeneratorImpl` is the bridge from Clang AST consumption to a `CodeGenModule` and final `llvm::Module`.
- Important symbols/configuration: `HandlingTopLevelDeclRAII` prevents re-entrant top-level emission and flushes deferred decls; `DeferredInlineMemberFuncDefs` delays inline member emission until linkage is stable; `IRGenFinished` gates late callbacks.
- Integration role: this is the default `CodeGenerator` implementation returned by `CreateLLVMCodeGen`. Frontend callbacks (`HandleTopLevelDecl`, `HandleTagDeclDefinition`, `HandleTranslationUnit`, etc.) are forwarded into `CodeGenModule`.
- Dependencies: `ASTContext`, `CompilerInstance`, `CodeGenModule`, `CGDebugInfo`, LLVM `Module`, and frontend option bundles (`HeaderSearchOptions`, `PreprocessorOptions`, `CodeGenOptions`).
- Notable behavior: initialization stamps target triple/data layout/SDK metadata onto the module; MSVC mode treats some inline static data members as definitions during tag completion; dllexported inherited ctors are eagerly emitted at class-definition time; OpenMP declare reduction/mapper decls are emitted from tag callbacks.
- Risks: deferred emission order matters, especially around anonymous structs/classes and PCH-triggered re-entrancy. Error handling is aggressive: if diagnostics report errors, the builder may be cleared and the module dropped, so downstream code must tolerate null/no module.
- Study notes: the file is mostly lifecycle/orchestration code. The core mental model is “frontend callback in, `CodeGenModule` action out,” with the RAII guard enforcing when deferred work is allowed to flush.

## `sources/llvm-project/clang/lib/CodeGen/ObjectFilePCHContainerWriter.cpp`
- Purpose: emits a serialized Clang AST/PCH buffer inside an object-file container, mainly to preserve debug-info discoverability and target-specific section layout.
- Important symbols/configuration: `PCHContainerGenerator` is an `ASTConsumer`; `DebugTypeVisitor` traverses decls to materialize standalone debug info; `CodeGenOpts` is locally tailored for debug-only emission (`FullDebugInfo`, `DebugTypeExtRefs`, forced `CodeModel`, single-thread model).
- Integration role: used by `ObjectFilePCHContainerWriter::CreatePCHContainerGenerator` to wrap a PCH into an object file via LLVM backend emission.
- Dependencies: `CodeGenModule`, `CGDebugInfo`, `BackendUtil`, `CompilerInstance`, `TargetRegistry`, and object-format distinctions (Wasm/Mach-O/COFF/ELF-like).
- Notable behavior: it builds a temporary LLVM module just to host debug info plus one AST payload section. Wasm stores the AST in `wasm.custom_sections`; other formats create an internal global `__clang_ast` with target-specific section naming.
- Risks: `DebugTypeVisitor` intentionally skips unsupported cases like C++ methods requiring `this` lowering, so container debug info is incomplete by design. Target lookup failures are fatal. Section naming and alignment are ABI/toolchain-sensitive, especially COFF’s eight-character constraint and DWO/signature conventions.
- Study notes: separate the two concerns: collecting debug type metadata during AST traversal, then emitting the prebuilt serialized AST bytes into a backend-generated object.

## `sources/llvm-project/clang/lib/CodeGen/PatternInit.cpp`
- Purpose: computes a constant “pattern initialization” value for arbitrary LLVM types, likely for debug/hardening-oriented initialization with recognizable bit patterns.
- Important symbols/configuration: `initializationPatternFor(CodeGenModule &, llvm::Type *)`; integer/pointer pattern uses repeated `0xAA...` on 64-bit-max-pointer targets and all-ones otherwise; floating-point pattern uses quiet NaNs with a maximal payload.
- Integration role: provides reusable constants for aggregate/array/struct initialization without target-specific code at each call site.
- Dependencies: `CodeGenModule`, `TargetInfo`, LLVM `Constant*`, `Type`, `APInt`, `ConstantExpr`, `ConstantFP`.
- Notable behavior: arrays and structs are built recursively; vectors use scalar-type handling through LLVM predicates. Padding is explicitly not handled here and is expected to be fixed up elsewhere with `replaceUndef`.
- Risks: pointer widths above 64 bits are unsupported and hard-fail. The pointer-pattern heuristic assumes unmappability or likely faulting rather than a formally reserved invalid address on every platform.
- Study notes: the design goal is recognizable, memsetting-friendly poison patterns, not language-level semantic initialization.

## `sources/llvm-project/clang/lib/CodeGen/PatternInit.h`
- Purpose: tiny declaration header for pattern initialization support.
- Important symbols/configuration: forward declarations for `llvm::Constant`, `llvm::Type`, `CodeGenModule`, and `initializationPatternFor`.
- Integration role: isolates the helper API so multiple codegen units can request the same initialization-pattern logic without pulling in LLVM/CodeGen implementation headers.
- Dependencies: none beyond forward declarations.
- Risks: minimal; correctness is entirely in the `.cpp`.
- Study notes: useful mainly as an API boundary marker.

## `sources/llvm-project/clang/lib/CodeGen/QualTypeMapper.cpp`
- Purpose: lowers Clang `QualType` into `llvm::abi::Type` descriptions, preserving ABI-relevant size/alignment/layout information for downstream ABI reasoning rather than normal LLVM IR typing.
- Important symbols/configuration: `QualTypeMapper::convertType` canonicalizes and caches; `convertTypeImpl` dispatches by `Type::TypeClass`; specialized lowering exists for builtins, arrays, vectors, records, enums, complex, matrices, member pointers, and Objective-C object forms.
- Integration role: this is a type-description bridge between Clang AST and LLVM’s ABI type library (`llvm/ABI/Types.h`), useful for layout/calling-convention style reasoning outside direct IR emission.
- Dependencies: `ASTContext`, `TargetInfo`, `ASTRecordLayout`, C++ record metadata, `llvm::abi::TypeBuilder`, and `DataLayout`.
- Notable behavior: C++ record lowering includes base classes, virtual bases, field offsets, polymorphic/vtable presence, and flags like `CanPassInRegisters`. Many unsupported or premature type classes fail fast with `reportFatalInternalError`.
- Risks: a prominent TODO notes lost attributed-type alignment during canonicalization. Pointer alignment handling depends on target address-space APIs and explicitly distinguishes function pointers using program address space. Several declared helpers in the header are not implemented here (`convertMatrixType`, `getTypeSize`, `getPointerSize`, `getPointerAlign`), suggesting either dead declarations or incomplete integration.
- Study notes: this is not LLVM IR type lowering. Read it as “ABI schema synthesis.” The most important routines are `convertRecordType`, `convertCXXRecordType`, and `computeFieldInfo`, because they expose what layout information the ABI layer preserves.

## `sources/llvm-project/clang/lib/CodeGen/QualTypeMapper.h`
- Purpose: declares `QualTypeMapper`, its caches, and conversion surface for mapping AST types into `llvm::abi::Type`.
- Important symbols/configuration: stores `ASTContext &`, `DataLayout &`, `llvm::abi::TypeBuilder`, and a `DenseMap<QualType, const llvm::abi::Type *>` cache; constructor requires a `BumpPtrAllocator` for ABI type allocation.
- Integration role: provides the reusable interface for ABI-type lowering and cache clearing, plus access to the underlying `TypeBuilder`.
- Dependencies: Clang AST/type headers, `TypeOrdering`, LLVM ABI types, `DataLayout`, `Allocator`.
- Risks: header declares helper methods not defined in the provided `.cpp`, which is a maintenance smell unless implemented elsewhere or intentionally unused. Cache keys are canonical `QualType`, so any ABI-significant information stripped before lookup must be handled manually.
- Study notes: the header makes the intended decomposition explicit: public `convertType`, private per-kind converters, and separate struct/union/C++ record helpers.

## `sources/llvm-project/clang/lib/CodeGen/SanitizerHandler.h`
- Purpose: defines the internal enum of sanitizer handler kinds used by codegen/runtime trap plumbing.
- Important symbols/configuration: `LIST_SANITIZER_CHECKS` macro table is the source of truth for handler enum name, runtime identifier stem, version, and human-readable trap message; `enum SanitizerHandler` is generated from it.
- Integration role: centralizes sanitizer check taxonomy so other code can stay table-driven and keep enum values/messages/runtime names synchronized.
- Dependencies: macro expansion only; no runtime code here.
- Risks: macro-list edits are high-impact because they affect enum ordering, names, and likely generated runtime symbol selection elsewhere. `BoundsSafety` intentionally has an empty message and special semantics.
- Study notes: treat this as an X-macro definition file more than a normal header.

## `sources/llvm-project/clang/lib/CodeGen/SanitizerMetadata.cpp`
- Purpose: emits LLVM sanitizer metadata for globals and registers type-sanitizer global/type associations.
- Important symbols/configuration: `SanitizerMetadata::reportGlobal` populates `llvm::GlobalVariable::SanitizerMetadata`; helper functions expand address/kernel-address masks and detect relevant sanitizer families.
- Integration role: `CodeGenModule` uses this to mark globals for ASan/HWASan/MemTag/TypeSan-aware instrumentation passes and runtime behavior.
- Dependencies: `CodeGenModule`, `SanitizerSet`/`SanitizerKind`, `NoSanitize` attributes, TBAA type info, LLVM named metadata (`llvm.tysan.globals`).
- Notable behavior: honors both command-line sanitizer set and per-decl `NoSanitize`/`DisableSanitizerInstrumentation`; marks dynamic-initialization globals specially for ASan; TypeSan metadata is skipped for char-like TBAA or incomplete/external definitions.
- Risks: mask expansion intentionally couples `Address` and `KernelAddress`, which is subtle. Duplicate TypeSan metadata is avoided by probing for an existing `MDNode`, so metadata identity semantics matter. Globals with incomplete/external types suppress `Type` handling until the defining site.
- Study notes: the file is narrowly scoped to globals, not per-instruction metadata. The main thing to track is how source-level suppression attributes become LLVM `SanitizerMetadata` bits.

## `sources/llvm-project/clang/lib/CodeGen/SanitizerMetadata.h`
- Purpose: declares the small helper class that reports sanitizer metadata for globals.
- Important symbols/configuration: `SanitizerMetadata(CodeGenModule &CGM)`, two `reportGlobal` overloads, and `disableSanitizerForGlobal`.
- Integration role: lightweight façade around `CodeGenModule` for metadata emission decisions tied to source locations, `QualType`, and sanitizer masks.
- Dependencies: Clang type/source-location/sanitizer headers and LLVM forward declarations.
- Risks: copy/assignment are disabled, so it is intended as a short-lived helper bound to one `CodeGenModule`.
- Study notes: this header is straightforward; the `.cpp` contains all policy.

## `sources/llvm-project/clang/include/clang/Analysis/PathDiagnostic.h`
- Purpose: declares the static analyzer’s path-diagnostic model: consumer options, consumer lifecycle, location abstraction, path-piece hierarchy, and the top-level `PathDiagnostic` object used to transport a bug path plus metadata.
- Important symbols: `PathDiagnosticConsumer` owns uniqued diagnostics via `llvm::FoldingSet`, exposes generation levels (`None`/`Minimal`/`Extensive`/`Everything`), and tracks emitted files through `FilesMade`; `PathDiagnosticLocation` normalizes `Stmt`/`Decl`/raw `SourceLocation` into a comparable location+range pair; `PathDiagnosticPiece` subclasses (`Event`, `Call`, `ControlFlow`, `Macro`, `Note`, `PopUp`) encode the rendered trace.
- Dependencies/integration: tightly coupled to AST (`Stmt`, `Decl`), CFG/exploded-graph concepts (`ProgramPoint`, `CallEnter`, `CallExitEnd`, `LocationContext`), `SourceManager`, and consumer backends like plist/HTML/SARIF. Risks/study notes: correctness depends on stable `Profile`/`FullProfile` semantics and valid source flattening across macros/files; cross-file support is opt-in per consumer, so multi-file traces are a compatibility boundary.

## `sources/llvm-project/clang/include/clang/Analysis/ProgramPoint.h`
- Purpose: defines the symbolic-execution coordinate system for Clang analysis; a `ProgramPoint` is a compact tagged location in CFG/AST execution used as state identity and diagnostic anchor.
- Important symbols: `ProgramPoint::Kind` spans CFG edges, pre/post statement points, implicit calls, call enter/exit, loop exits, and `Epsilon`; storage is bit-packed across `Data2`, `L`, and `Tag` using `PointerIntPair`; typed wrappers (`PreStmt`, `PostStore`, `CallEnter`, `CallExitEnd`, etc.) provide safe accessors.
- Dependencies/integration: depends on `AnalysisDeclContext`, `CFG`, `LocationContext`, `Stmt`, `ReturnStmt`, and `ProgramPointTag`; used by the analyzer core and by `PathDiagnosticLocation::create(const ProgramPoint&)`. Risks/study notes: the representation assumes `Kind` fits in split 2-bit fields and that consumers respect the typed wrapper contracts; `DenseMapInfo` uses synthetic `BlockEntrance` keys, so null/sentinel handling is intentionally non-obvious.

## `sources/llvm-project/clang/include/clang/Analysis/RetainSummaryManager.h`
- Purpose: declares the retain-count checker’s summary system for Objective-C, Core Foundation, and OSObject APIs, describing ownership effects of calls without fully inlining implementations.
- Important symbols: `ObjKind`, `ArgEffectKind`, `ArgEffect`, and `RetEffect` model ownership transitions; `RetainSummary` stores per-argument/default/receiver/`this` effects plus return effect; `RetainSummaryManager` owns caches for functions and ObjC selectors, default ARC/non-ARC policies, annotation handling, and summary synthesis helpers.
- Dependencies/integration: depends on AST decl/attr/types, `AnyCall`, selector helpers, immutable maps, and `FoldingSet`; it is an analysis policy layer feeding the retain-count checker and related call evaluation logic. Risks/study notes: summary precision hinges on annotations, selector caches, superclass fallback, and ARC mode; the global `using namespace clang;` / `using namespace ento;` in a header is notable and increases namespace bleed risk for includers.

## `sources/llvm-project/clang/include/clang/Analysis/SelectorExtras.h`
- Purpose: tiny helper layer for constructing Objective-C keyword selectors from identifier names in checker/analysis code.
- Important symbols: `getKeywordSelector` variadically interns selector pieces through `ASTContext::Idents` and `Selectors`; `lazyInitKeywordSelector` memoizes a `Selector` once.
- Dependencies/integration: depends only on `ASTContext`; used by retain-summary setup and any analysis code that wants selector construction without manual `SmallVector` assembly. Risks/study notes: the API assumes at least one keyword via `static_assert`; arguments are names, not pre-resolved `IdentifierInfo*`, so callers must pass strings/compatible identifiers consistently.

## `sources/llvm-project/clang/include/clang/Analysis/Support/BumpVector.h`
- Purpose: provides a `SmallVector`-like container whose storage comes from `llvm::BumpPtrAllocator`, favoring cheap bulk allocation over element-wise deallocation.
- Important symbols: `BumpVectorContext` either owns or borrows a bump allocator; `BumpVector<T>` tracks raw `Begin`/`End`/`Capacity`, supports `push_back`, `insert`, `reserve`, and leaks old buffers on growth by design.
- Dependencies/integration: relies on LLVM allocator support and low-level object lifetime utilities; suitable for analysis workloads where vectors are short-lived and reclaimed with the allocator arena. Risks/study notes: growth intentionally leaks prior buffers, move assignment/copy are disabled on context, and class-vs-POD paths are specialized with `std::is_class`, so non-trivial types deserve scrutiny.

## `sources/llvm-project/clang/include/clang/Analysis/Support/FixitUtil.h`
- Purpose: declares source-text extraction helpers used when building fix-it hints from AST nodes and declarator structure.
- Important symbols: `getPointeeTypeText`, `getPointee2TypeText`, `getRangeText`, `getVarDeclIdentifierText`, `getExprText`, `getPastLoc`, and identifier/nested-name location helpers; APIs return `std::optional` to signal source-unrecoverable cases.
- Dependencies/integration: depends on AST decl/expr nodes, `SourceManager`, `LangOptions`, and `Lexer::getLocForEndOfToken`; used by analysis/fix-it producers that need source-preserving rewrites instead of type pretty-printing. Risks/study notes: comments explicitly call out `TypeLoc` qualifier gaps, so callers must handle split qualifier reconstruction and invalid macro/range cases carefully.

## `sources/llvm-project/clang/include/clang/Basic/AArch64ACLETypes.def`
- Purpose: macro-driven type database for AArch64 Neon/SVE builtin and pseudo-builtin types, used to generate consistent declarations/enums/singletons in multiple compilation units.
- Important symbols/configuration: defines fallback macros for `NEON_VECTOR_TYPE`, `SVE_TYPE`, `SVE_VECTOR_TYPE_*`, `SVE_PREDICATE_TYPE_*`, `SVE_OPAQUE_TYPE`, and `SVE_SCALAR_TYPE`; the body enumerates Neon vectors, SVE scalar/vector/predicate/opaque types, including tuple arities (`NF`) and element metadata.
- Dependencies/integration: consumed by includers that predefine the macros to emit AST builtin types, mangling tables, or target metadata; the file is pure data plus macro plumbing. Risks/study notes: macro signatures must stay synchronized with includers, and the final `#undef` cleanup is part of the contract; tuple/vector metadata is ABI-relevant for builtin type identity.

## `sources/llvm-project/clang/include/clang/Basic/AArch64CodeGenUtils.h`
- Purpose: shared AArch64 codegen mapping tables from Clang builtin IDs to LLVM intrinsics, intended for both classic CodeGen and ClangIR.
- Important symbols/configuration: bitflag modifiers (`AddRetType`, `VectorizeArgTypes`, `UnsignedAlts`, `Use64BitVectors`, etc.), `ARMVectorIntrinsicInfo`, and two large inline tables `AArch64SIMDIntrinsicMap` and `AArch64SISDIntrinsicMap`; `NEONMAP0/1/2` macros compact table entries.
- Dependencies/integration: depends on `TargetBuiltins.h` and LLVM intrinsic enums for generic and AArch64-specific intrinsics; this is a central dispatch table for lowering Neon/crypto/bfloat/mfloat builtins. Risks/study notes: table correctness is highly ABI/codegen sensitive, especially alternate signed/unsigned intrinsic selection and type-modifier interpretation; comments admit the “SISD” table name is broader than its true contents.

## `sources/llvm-project/clang/include/clang/Basic/ABI.h`
- Purpose: declares small enums describing constructor/destructor ABI variants needed by codegen, mangling, and thunk emission.
- Important symbols: `CXXCtorType` (`Complete`, `Base`, `Comdat`, closure variants, `Unified`) and `CXXDtorType` (`Deleting`, `Complete`, `Base`, `Comdat`, `Unified`, `VectorDeleting`).
- Dependencies/integration: standalone ABI vocabulary used across C++ semantic/codegen layers. Risks/study notes: these enum values are part of internal cross-component contracts; adding/reordering variants is low-level and can ripple into mangling and runtime entrypoint selection.

## `sources/llvm-project/clang/include/clang/Basic/ABIVersions.def`
- Purpose: X-macro database enumerating Clang ABI compatibility modes and documenting the intentional behavior regressions preserved for each mode.
- Important symbols/configuration: requires `ABI_VER_MAJOR_MINOR`, `ABI_VER_MAJOR`, and `ABI_VER_LATEST` to be defined together; entries cover versions 3.8 through 21 and `Latest`, with comments describing exact compatibility quirks.
- Dependencies/integration: included by code that builds ABI-version enums, parsers, or compatibility switches; the comments are effectively the behavioral spec for historical modes. Risks/study notes: version-to-bug mapping is ABI-critical and easy to misuse if consumers ignore the documented semantics; the preprocessor guard intentionally fails partial macro setup.

## `sources/llvm-project/clang/include/clang/Basic/AMDGPUTypes.def`
- Purpose: macro database for AMDGPU-specific builtin types such as opaque resource handles, named barriers, and feature predicates.
- Important symbols/configuration: fallback wrappers for `AMDGPU_OPAQUE_PTR_TYPE`, `AMDGPU_NAMED_BARRIER_TYPE`, and `AMDGPU_FEATURE_PREDICATE_TYPE`, each lowering to `AMDGPU_TYPE`; entries encode width, alignment, and address-space/scope metadata.
- Dependencies/integration: consumed by AST/type-generation code that defines `AMDGPU_TYPE`; like other `.def` files, it is data-only and relies on includer-provided macro behavior. Risks/study notes: widths/alignments are ABI-visible for builtin type layout, and the file assumes `AMDGPU_TYPE` exists before inclusion.

## `sources/llvm-project/clang/include/clang/Basic/ASTNode.td`
- Purpose: minimal TableGen-facing declarations establishing a few class names used by Clang AST TableGen descriptions.
- Important symbols: forward declarations for `HasProperties`, `ASTNode : HasProperties`, and `AttrSubject`.
- Dependencies/integration: this is not C++ implementation logic but `.td` schema scaffolding used by TableGen sources that need shared base-class names. Risks/study notes: extremely small, but any rename here would break downstream `.td` inheritance chains rather than C++ compilation sites.

## `sources/llvm-project/clang/include/clang/Basic/ASTSourceDescriptor.h`
- Purpose: abstracts an imported AST source, covering both modules and PCHs, for debug-info and import bookkeeping.
- Important symbols: `ASTSourceDescriptor` stores module name/path/AST file/signature and optional `Module*`; constructors accept raw PCH data or a `Module&`, and `getModuleName()` hides whether the source is module-backed or PCH-backed.
- Dependencies/integration: depends on `Module.h`, `ASTFileSignature`, and LLVM string types; this sits at the boundary between module/PCH infrastructure and debug metadata consumers. Risks/study notes: members are `StringRef`, so lifetime of backing strings matters; mixed module/PCH abstraction means callers should not assume `ClangModule` is present.

## `sources/llvm-project/clang/include/clang/Basic/AddressSpaces.h`
- Purpose: defines Clang’s language-level address space enum and conversion helpers between AST-visible address spaces and target numeric spaces.
- Important symbols/configuration: `LangAS` enumerates OpenCL, CUDA, SYCL, pointer-size, HLSL, and Wasm spaces, with `FirstTargetAddressSpace` as the boundary; helpers include `isTargetAddressSpace`, `toTargetAddressSpace`, `getLangASFromTargetAS`, and `isPtrSizeAddressSpace`.
- Dependencies/integration: used by `QualType` address-space qualifiers and target lowering layers through `LangASMap`. Risks/study notes: enum ordering is semantically important because target address spaces are offset from `FirstTargetAddressSpace`; adding new language spaces changes that offset and must be coordinated globally.

## `sources/llvm-project/clang/include/clang/Basic/AlignedAllocation.h`
- Purpose: encodes minimum OS version support for C++17 aligned allocation functions.
- Important symbols/configuration: `alignedAllocMinVersion(llvm::Triple::OSType)` maps Darwin/macOS/iOS/tvOS/watchOS/zOS to version tuples and uses `llvm_unreachable` for unsupported OS enums.
- Dependencies/integration: depends on LLVM `Triple`, `VersionTuple`, and error handling; likely used in semantic/runtime availability checks for aligned `operator new/delete`. Risks/study notes: the switch is intentionally exhaustive for supported Apple/zOS cases only, so new OS enumerators require maintenance or they hit `llvm_unreachable`.

## `sources/llvm-project/clang/include/clang/Basic/AllDiagnosticKinds.inc`
- Purpose: aggregation include that pulls every generated `Diagnostic*Kinds.inc` file in the exact ID partition order expected by `DiagnosticIDs`.
- Important symbols/configuration: ordered includes from common/driver/frontend through lex/parse/AST/sema/analysis/refactoring/installapi/trap; comments note clang-format is disabled because include order is semantically significant.
- Dependencies/integration: consumed where a single ordered stream of all diagnostic kind definitions is needed. Risks/study notes: order is the contract; changing it can silently break ID sorting/partition assumptions instead of producing obvious compile errors.

## `sources/llvm-project/clang/include/clang/Basic/AllDiagnostics.h`
- Purpose: convenience umbrella header that includes all public diagnostic category headers and exposes a helper for compile-time string sizing.
- Important symbols: includes every `Diagnostic*.h` header plus `StringSizerHelper` and `STR_SIZE(str, fieldTy)` to validate that fixed-width diagnostic string fields are large enough.
- Dependencies/integration: sits above all diagnostic subsystems and is useful where broad diagnostic enum/category access is needed. Risks/study notes: `STR_SIZE` is a compile-time guard, so field-type narrowing errors surface early; otherwise this file is mostly aggregation and inherits rebuild cost from all included diagnostic headers.

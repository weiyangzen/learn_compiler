## `sources/llvm-project/clang/lib/Sema/SemaDeclAttr.cpp`

Partial chunk of Clang semantic analysis for declaration attributes. This file validates parsed attributes, emits diagnostics, merges/replaces existing semantic attributes, and attaches final `Attr` nodes to `Decl` objects using `D->addAttr(...)`.

Purpose:
- Implements many `handle*Attr` routines for declaration attributes: thread-safety, availability, visibility, alignment, ABI/calling convention, CUDA/HIP/OpenCL, sanitizer, format checking, ownership, Microsoft attributes, target multiversioning, section/code segment placement, and more.
- Provides reusable `Sema` helpers such as `checkStringLiteralArgumentAttr`, `CheckCallingConvAttr`, `AddAlignedAttr`, `mergeAvailabilityAttr`, `mergeVisibilityAttr`, `mergeDLLImportAttr`, etc.
- Converts parsed attribute arguments into checked AST-level semantic attributes.

Important symbols and behavior:
- `checkStringLiteralArgumentAttr(...)`: central string literal validation; also accepts identifier arguments in one overload with a fix-it hint.
- Thread-safety helpers: `checkAttrArgsAreCapabilityObjs`, `typeHasCapability`, `checkThreadSafetyAttrSubject`, `checkInstantiatedThreadSafetyAttrs`.
- Availability handling: `handleAvailabilityAttr`, `mergeAvailabilityAttr`, `mergeAndInferAvailabilityAttr`, `shouldInferAvailabilityAttribute`; includes Darwin/XROS/watchOS/tvOS/Mac Catalyst inference and version remapping.
- ABI/linkage/codegen-sensitive handlers: `handleAliasAttr`, `handleIFuncAttr`, `handleTLSModelAttr`, `handleSectionAttr`, `handleCodeSegAttr`, `handleCodeModelAttr`, `handleTargetAttr`, `handleTargetClonesAttr`, `handleCPUSpecificAttr`.
- Alignment/type-layout handlers: `handlePackedAttr`, `AddAlignedAttr`, `AddAlignValueAttr`, `CheckAlignasUnderalignment`, `handleModeAttr`, `AddModeAttr`, `handleNoUniqueAddressAttr`, `handleRandomizeLayoutAttr`.
- Calling convention path: `CheckCallingConvAttr` maps parsed attrs to `CallingConv`, validates against `TargetInfo`, handles CUDA/SYCL auxiliary target checks, and caches the result on `ParsedAttr`.
- GPU/offload handlers: CUDA/HIP attributes such as `handleGlobalAttr`, `handleDeviceAttr`, `handleSharedAttr`, `handleLaunchBoundsAttr`, `handleClusterDimsAttr`, `CreateLaunchBoundsAttr`.
- Format checking: `handleFormatAttrCommon`, `handleFormatAttr`, `handleFormatMatchesAttr`, `mergeFormatAttr`, `mergeFormatMatchesAttr`.
- Conflict/merge patterns are common: existing attributes may be dropped, ignored, diagnosed, or merged depending on semantic compatibility.

Dependencies:
- Heavy integration with Clang AST/Sema infrastructure: `Decl`, `FunctionDecl`, `VarDecl`, `CXXRecordDecl`, `ParsedAttr`, `AttributeCommonInfo`, `ASTContext`, `TargetInfo`, diagnostics, type system, and expression constant evaluation.
- Uses target-specific Sema adapters: `SemaARM`, `SemaX86`, `SemaRISCV`, `SemaPPC`, `SemaCUDA`, etc.
- Uses LLVM support utilities: `StringSwitch`, `APSInt`, `Triple`, Mach-O section parser, demangler, sorting/unique helpers.

Integration role:
- This is a semantic gate between parser-level attributes and AST/codegen-visible attributes.
- Many checks directly protect ABI/codegen correctness: calling conventions, section names, visibility, DLL import/export, packed/aligned layout, CUDA launch bounds, target multiversioning, alias/ifunc target marking, and machine modes.
- Diagnostics here define user-facing compiler behavior for invalid or conflicting attributes.

Risks:
- Attribute ordering matters in places, e.g. `reentrant_capability` requires prior `capability`.
- Merge logic can silently drop or replace attributes; changes risk redeclaration behavior regressions.
- Target-specific branches are dense and ABI-sensitive, especially Darwin availability inference, COFF/DLL behavior, CUDA/SYCL auxiliary targets, and calling convention validation.
- Several handlers deliberately defer checks for templates/dependent expressions; eager validation could change instantiation behavior.
- Some comments mark heuristic or incomplete behavior, such as smart-pointer thread-safety checks, `isKnownToAlwaysThrow`, transparent union ABI checks, and format/ownership analyzer integration.

Study notes:
- Track the common pattern: validate arity and argument types, validate declaration subject, check target/language constraints, merge conflicts, then allocate an `Attr` in `S.Context`.
- For new attributes, look for an existing analogous `handle*Attr` plus `merge*Attr` pair.
- For ABI-relevant changes, inspect both diagnostics and downstream codegen assumptions; this file often encodes compatibility behavior rather than purely local validation.
- This chunk ends mid-`handleVTablePointerAuthentication`, so pointer-authentication handling is incomplete in the provided view.

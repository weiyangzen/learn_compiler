## `sources/llvm-project/clang/lib/CodeGen/CodeGenModule.cpp`

This chunk implements major parts of Clang IR generation for globals, top-level declarations, literals, metadata, Objective-C support, OpenMP declarations, CFI metadata, and ABI-specific linkage behavior.

**Purpose**

The code is centered on `CodeGenModule`, which coordinates translation-unit level emission into an LLVM `Module`. It decides LLVM linkage for C/C++ declarations, emits function and variable definitions, creates aliases/ifuncs, materializes string literals and temporaries, handles Objective-C synthesized methods, emits top-level declarations, and attaches metadata used by debug info, coverage, sanitizers, CFI, and downstream tooling.

**Important Symbols And Behavior**

- `isVarDeclStrongDefinition(...)` determines whether a `VarDecl` must avoid common linkage. It accounts for `-fno-common`, initializers, `extern`, section attributes, TLS, weak import, COMDAT, Microsoft ABI alignment rules, and MSVC common-symbol alignment limits.
- `CodeGenModule::getLLVMLinkageForDeclarator(...)` maps Clang `GVALinkage` to LLVM linkage. It handles weak attributes, available externally definitions, discardable ODR, strong ODR, CUDA/HIP device linkage, C tentative definitions, `selectany`, and strong external linkage.
- `replaceUsesOfNonProtoConstant(...)` and `ReplaceUsesOfNonProtoTypeWithRealFunction(...)` rewrite existing calls to an old unprototyped function declaration so direct calls target the real function type, dropping extra args when safe.
- `EmitGlobalFunctionDefinition(...)` emits a function body: computes `CGFunctionInfo`, creates/gets the LLVM function, sets linkage/properties/COMDAT, generates IR through `CodeGenFunction`, applies attributes, registers constructor/destructor attributes, and emits OpenMP declare-target metadata.
- `EmitAliasDefinition(...)` and `emitIFuncDefinition(...)` create LLVM `GlobalAlias` and `GlobalIFunc` objects, including cyclic alias checks and replacement of prior declarations.
- `GetAddrOfConstantCFString(...)`, `GetAddrOfConstantStringFromLiteral(...)`, and `GetAddrOfConstantCString(...)` emit uniqued string globals, CFString objects, ABI-specific Swift/CoreFoundation layouts, sections, alignments, and sanitizer/debug metadata.
- `GetAddrOfGlobalTemporary(...)` creates globals for lifetime-extended temporaries, including recursion placeholders, constant initializer emission, address-space casts, TLS handling, COMDAT, and linkage adjustment.
- `EmitTopLevelDecl(...)` is the central top-level declaration dispatcher. It handles functions, variables, namespaces, records/enums for debug info, Objective-C declarations, pragmas, linkage specs, file-scope asm, imports/modules, OpenMP/OpenACC/HLSL declarations, typedefs, and aliases.
- `AddDeferredUnusedCoverageMapping(...)`, `ClearUnusedCoverageMapping(...)`, and `EmitDeferredUnusedCoverageMappings(...)` manage empty coverage mappings for functions that have bodies but may not otherwise be emitted.
- `EmitStaticExternCAliases(...)` emits aliases for internal-linkage declarations inside `extern "C"` regions when target policy allows it.
- `CheckAndReplaceExternCIFuncs(...)` safely redirects ifunc resolvers from an unmangled extern-C symbol to the actual C++ function when all uses are compatible.
- `CreateMetadataIdentifier*`, `AddVTableTypeMetadata(...)`, and `NeedAllVtablesTypeId(...)` build LLVM type metadata for CFI and vtable checks.
- `getNaturalTypeAlignment(...)` computes alignment plus base/TBAA info, respecting typedef alignment attributes, incomplete types, C++ pointee alignment, `unaligned`, and `MaxTypeAlign`.
- `printPostfixForExternalizedDecl(...)` generates CUDA/HIP-oriented unique symbol postfixes using source file identity, macro hash, or CUID hash.
- `requireVectorDestructorDefinition(...)` handles MS ABI vector deleting destructor requirements, replacing a previously emitted alias/scalar deleting destructor when a real vector deleting destructor body becomes required.

**Dependencies**

This code is tightly integrated with Clang AST and LLVM IR APIs:

- Clang AST nodes: `Decl`, `VarDecl`, `FunctionDecl`, `CXXRecordDecl`, `ObjCImplementationDecl`, `StringLiteral`, `MaterializeTemporaryExpr`, `ImportDecl`, OpenMP/OpenACC/HLSL decls.
- Clang codegen infrastructure: `CodeGenFunction`, `CGFunctionInfo`, `CGDebugInfo`, `ConstantEmitter`, `ConstantInitBuilder`, `CodeGenPGO`, `TargetCodeGenInfo`, `ObjCRuntime`, `OpenMPRuntime`, `CXXABI`.
- LLVM IR objects: `llvm::Module`, `llvm::GlobalVariable`, `llvm::Function`, `llvm::GlobalAlias`, `llvm::GlobalIFunc`, `llvm::Constant`, `llvm::Metadata`, `llvm::NamedMDNode`, `llvm::AttributeList`.
- Target/configuration inputs: language options, codegen options, sanitizer options, target triple/object format, ABI kind, address spaces, debug/coverage settings, file system status, preprocessor macro list.

**Integration Role**

This chunk is a translation-unit orchestration layer. It bridges semantic declarations from Sema/AST to concrete LLVM IR globals, functions, aliases, metadata, and sections. Many later LLVM passes depend on the precise decisions made here: linkage controls deduplication and visibility, metadata controls CFI/sanitizer/debug behavior, section placement affects object layout, and alias/ifunc handling affects symbol resolution.

**Risks**

- Linkage rules are highly target- and ABI-sensitive; small changes can alter symbol visibility, COMDAT behavior, weak/common semantics, or CUDA/HIP device linkage.
- Alias and ifunc replacement mutates existing LLVM globals and uses; unsafe broadening could break references or erase symbols still needed elsewhere.
- String and CFString emission depends on object format, Swift/CoreFoundation ABI variant, alignment, and section naming; mistakes can cause runtime ABI incompatibility.
- `GetAddrOfGlobalTemporary` has recursion-placeholder logic; incorrect replacement or address-space handling can leave invalid globals or wrong pointer types.
- `EmitTopLevelDecl` is a large dispatcher. Adding new decl kinds or changing fallthrough behavior can silently skip required emission or duplicate work.
- Coverage/debug/sanitizer metadata paths are conditional and easy to regress because they often affect tooling rather than normal execution.
- MS ABI vector deleting destructor replacement deliberately removes existing IR objects; this relies on exact assumptions about prior alias emission.

**Study Notes**

Read this chunk as policy-heavy glue code rather than algorithmic code. The most important pattern is: inspect AST declaration properties, choose LLVM representation/linkage/metadata, then delegate body generation to specialized emitters such as `CodeGenFunction`, ABI classes, or runtimes. When studying or modifying it, keep target triple, language mode, ABI, sanitizer/debug options, and object format in view; most branches exist because one of those dimensions changes LLVM IR legality or runtime behavior.

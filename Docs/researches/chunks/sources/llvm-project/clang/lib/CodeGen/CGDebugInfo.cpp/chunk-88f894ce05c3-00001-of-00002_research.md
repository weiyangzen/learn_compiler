## `sources/llvm-project/clang/lib/CodeGen/CGDebugInfo.cpp`

This chunk implements most of Clang CodeGen’s debug-info coordinator, centered on `CGDebugInfo`. It translates Clang AST/source constructs into LLVM debug metadata via `llvm::DIBuilder`, including compile units, files, types, functions, lexical scopes, variables, blocks, Objective-C entities, templates, namespaces/imports, vtables, call-site metadata, and retained/forward-declared metadata finalization.

Important visible symbols and mechanisms:

- `CGDebugInfo::CGDebugInfo` initializes debug emission from `CodeGenModule` options and immediately calls `CreateCompileUnit()`.
- `CreateCompileUnit()` builds the `DICompileUnit`, selecting source language, producer, emission kind, split DWARF fields, name-table kind, sysroot/SDK, checksums, embedded source, and optimization/profiling flags.
- File/source helpers include `getOrCreateFile`, `createFile`, `computeChecksum`, `getSource`, `remapDIPath`, `getLineNumber`, `getColumnNumber`, and `setLocation`.
- Type construction is split by Clang type class through `CreateTypeNode()` and many overloads of `CreateType(...)`: builtin, pointer/reference, array/vector/matrix, record, enum, typedef, function, Objective-C, block pointer, member pointer, atomic, template alias, `_BitInt`, OpenCL/HLSL/RVV/SVE/AMDGPU/WebAssembly-specific types.
- Caches and replacement maps are central: `TypeCache`, `DIFileCache`, `RegionMap`, `DeclCache`, `SPCache`, `StaticDataMemberCache`, `ReplaceMap`, `FwdDeclReplaceMap`, `ModuleCache`, `NamespaceCache`, `ObjCInterfaceCache`, and `ObjCMethodCache`.
- Scope tracking relies on `LexicalBlockStack`, `FnBeginRegionCount`, `CurLoc`, `CurInlinedAt`, and RAII helpers `ApplyDebugLocation`, `ApplyInlineDebugLocation`, and `ApplyAtomGroup`.
- Debug-key-instruction support appears through `addInstSourceAtomMetadata`, `addInstToCurrentSourceAtom`, `addInstToSpecificSourceAtom`, and function-local atom tracking in `KeyInstructionsInfo`.
- Record/class emission is handled by `CreateTypeDefinition(const RecordType *)`, `CreateLimitedType`, `getOrCreateRecordFwdDecl`, `CollectRecordFields`, `CollectCXXBases`, `CollectCXXMemberFunctions`, `CollectVTableInfo`, and related helpers.
- Function emission flows through `emitFunctionStart`, `EmitFunctionDecl`, `EmitFunctionEnd`, `EmitInlineFunctionStart`, `EmitInlineFunctionEnd`, `getOrCreateFunctionType`, `getFunctionDeclaration`, and function forward/stub creation.
- Variable emission includes `EmitDeclare`, `EmitDeclareOfAutoVariable`, `EmitDeclareOfArgVariable`, `EmitGlobalVariable`, `EmitExternalVariable`, `EmitPseudoVariable`, and block/byref-specific variants.
- Finalization happens in `finalize()`, which resolves temporary Objective-C interface declarations, forward type replacements, forward decl replacements, retained types, then calls `DBuilder.finalize()`.

Key dependencies:

- Clang AST and semantic APIs: `ASTContext`, `SourceManager`, `Decl*`, `Type*`, `RecordLayout`, `VTableBuilder`, template declarations, Objective-C declarations, attributes.
- Clang CodeGen internals: `CodeGenModule`, `CodeGenFunction`, `CGBuilderTy`, `CGBlocks`, `CGCXXABI`, `CGObjCRuntime`, `CGRecordLayout`, `ConstantEmitter`, `TargetInfo`.
- LLVM IR/debug APIs: `llvm::DIBuilder`, `DIFile`, `DICompileUnit`, `DIType`, `DISubprogram`, `DILocation`, `DIGlobalVariableExpression`, `Instruction`, `CallBase`, `Module`, `DataLayout`.
- LLVM support utilities for hashing/path handling/profiling: `MD5`, `SHA1`, `SHA256`, `sys::path`, `TimeTraceScope`.

Configuration-sensitive behavior is extensive. Visible switches include `DebugInfoKind`, `DebugTypeExtRefs`, `EmitCodeView`, `DwarfVersion`, `DebugStrictDwarf`, `DebugColumnInfo`, `DebugInfoMacroExpansionLoc`, `DebugPrefixMap`, `EmbedSource`, `DebugSrcHash`, `DebugTemplateAlias`, `DebugFwdTemplateParams`, `DebugOmitUnreferencedMethods`, `DebugStructorDeclLinkageNames`, `DebugKeyInstructions`, `DebugInfoForProfiling`, `PseudoProbeForProfiling`, `DebugNameTable`, `SplitDwarf*`, `DebuggerTuning`, and target ABI/triple properties.

Integration role:

- This file is the bridge from Clang’s AST/source model to LLVM’s debug metadata model.
- It is invoked during IR generation to attach debug locations to instructions, describe emitted functions/globals, describe local variables and parameters, and create type metadata referenced by those entities.
- It coordinates with ABI-specific layout logic for C++ vtables, bases, member pointers, Objective-C ivars/properties, block captures, CUDA/OpenCL address spaces, BPF BTF annotations, and target-specific scalable/vector types.
- It also manages incomplete/forward metadata and resolves it at finalization, which is important for recursive types and declarations emitted before definitions.

Risks and sharp edges visible in this chunk:

- Many paths depend on exact ABI/layout conventions. Examples include C++ virtual base offsets, MS inheritance model flags, Itanium constructor/destructor linkage naming, Objective-C non-fragile ivar offsets, block layout fields, and scalable vector DWARF expressions.
- Metadata caching is correctness-critical. Incorrect cache keys or premature replacement can produce stale forward declarations, duplicate metadata, or broken recursive type references.
- Location handling has subtle macro, presumed-location, column-info, and lexical-block-file behavior; changing it can affect debugger stepping and file attribution.
- Reduced debug info modes intentionally omit definitions under complex rules such as constructor homing, vtable ownership, external AST definitions, clang modules, and `dllimport`.
- The type unwrapping pipeline in `UnwrapTypeForDebugInfo()` must stay aligned with `CreateTypeNode()`; unsupported sugared/dependent types reaching codegen trigger `llvm_unreachable`.
- Template-name simplification depends on `HasReconstitutableArgs()` and can affect debugger name lookup/interoperability.
- Several comments mark known limitations/FIXMEs: bitfield separator ABI use, DWARF representation of matrix/vector masks, noexcept reconstitution, constructor homing heuristics, anonymous type names, and function declaration/definition modeling.

Study notes:

- Start with `CreateCompileUnit()`, `getOrCreateFile()`, and `EmitLocation()` to understand the source-location pipeline.
- Then follow `getOrCreateType()` → `UnwrapTypeForDebugInfo()` → `CreateTypeNode()` for type emission.
- For C++ records, trace `CreateType(const RecordType *)`, `CreateLimitedType()`, and `CreateTypeDefinition(const RecordType *)`.
- For function debug info, trace `emitFunctionStart()` and `getOrCreateFunctionType()`.
- For variables, compare `EmitDeclare()` for locals/params with `EmitGlobalVariable()` for globals.
- Treat this as a metadata orchestration file rather than normal codegen: most functions do not emit executable IR directly, but attach or construct LLVM debug metadata consumed later by LLVM backends/debuggers.

## `sources/llvm-project/clang/lib/Serialization/ASTWriter.cpp`

Partial view: bytes 0-262144 of Clang’s AST serialization writer.

**Purpose:** Implements much of `ASTWriter`, the component that emits Clang AST/PCH/PCM/BMI data into LLVM bitstream format. This chunk covers type/type-location serialization, block/record declarations, control/unhashed-control blocks, source/input/header/preprocessor serialization, identifier/selectors lookup tables, decl-context lookup tables, special Sema state, path/source-location adjustment, and the main `WriteAST`/`WriteASTCore` orchestration up to template argument loc writing.

**Important symbols and configuration:**
- `ASTWriter::WriteAST` writes the `CPCH` header, block info, then delegates to `WriteASTCore`.
- `WriteASTCore` sequences serialization: non-affecting input computation, unhashed control, control block, decls/types, source manager, comments, preprocessor, header search, selectors, identifiers, pragmas, submodules, special records, statistics, extensions, and final signature backpatching.
- `WriteBlockInfoBlock`, `EmitBlockID`, `EmitRecordID`, `AddStmtsExprs` register bitstream block/record names for diagnostics and compatibility.
- `ASTTypeWriter`, `TypeLocWriter`, `ASTWriter::WriteType`, `WriteTypeAbbrevs` serialize `QualType`, concrete `Type` classes, and source-level `TypeLoc` data.
- `writeUnhashedControlBlock`, `createSignature`, `createSignatureForNamedModule`, `backpatchSignature` manage PCM/BMI signatures. Named C++ modules hash the full file plus exported/used module signatures; implicit modules can hash AST content when `ModulesHashContent` is enabled.
- `WriteControlBlock` serializes metadata, module names/directories, imports, language/codegen/target/filesystem/header-search/preprocessor options, original file, and input files.
- `WriteInputFiles` records affecting input files, size/time, transient/overridden/module-map/top-level flags, optional content hashes, and offsets.
- `computeNonAffectingInputFiles` prunes non-affecting module-map source-location entries when `ModulesPruneNonAffectingModuleMaps` is enabled.
- `WriteSourceManagerBlock` serializes file, buffer, and macro-expansion `SLocEntry` records, optional compressed buffer blobs, source-location offsets, and line-table data.
- `WritePreprocessor` and `WritePreprocessorDetail` serialize macro histories, macro definitions/tokens, module macros, preprocessing records, skipped ranges, `__COUNTER__`, unsafe-buffer opt-out maps, and preamble conditional state.
- `WriteHeaderSearch` builds an on-disk chained hash table of `HeaderFileInfo`, known module headers, missing headers, and pragma-once/import/header-dir metadata.
- `WriteSubmodules` serializes module definitions, headers, imports, exports, affecting modules, link libraries, conflicts, config macros, initializers, export-as names, and child-demand-load records.
- `WriteIdentifierTable`, `ASTIdentifierTableTrait`, `WriteSelectors`, `ASTMethodPoolTrait` emit lazy lookup hash tables for identifiers, ObjC selectors, macro offsets, declarations, and method pools.
- `GenerateNameLookupTable`, `WriteDeclContextVisibleBlock`, `WriteDeclContextVisibleUpdate` build visible lookup tables, including C++20 named-module module-local and TU-local lookup partitions.
- Reduced BMI handling appears throughout via `GeneratingReducedBMI`, eliding unreachable/internal declarations, lazy updates, and avoiding merged lookup tables in some cases.
- Path relocation is handled through `BaseDirectory`, `PreparePathForOutput`, `AddPath`, `AddPathBlob`, and `adjustFilenameForRelocatableAST`.

**Dependencies:** Dense integration with Clang AST/Sema/Lex/Basic/Serialization APIs and LLVM support libraries. Uses `llvm::BitstreamWriter`, `OnDiskChainedHashTableGenerator`, `MultiOnDiskHashTableGenerator`, SHA1 signatures, xxh3 content hashes, endian writers, ULEB128, zstd/zlib compression, source-manager internals, module maps, diagnostics, identifier resolver, ObjC method pools, and serialization bitcode enums from `ASTBitCodes.h`.

**Integration role:** This file is the writer-side counterpart to AST/PCH/module deserialization. It defines the physical binary layout for many serialized records and lookup tables consumed lazily by `ASTReader`. It also bridges compiler front-end state from `Preprocessor`, `Sema`, `ASTContext`, `SourceManager`, `HeaderSearch`, and `ModuleMap` into stable-ish bitstream records.

**Risks and sharp edges:**
- Many records rely on non-stable enum encodings marked by `FIXME`, such as macro directive kinds, token kinds/flags, file characteristics, module kinds, and attributes.
- Reader/writer ordering is critical: source-location adjustments must be computed early; source-location offsets must precede line tables; function-body update records are emitted last for lazy loading.
- Reduced BMI paths intentionally skip or defer data; incorrect reachability or lookup filtering could cause missing declarations or stale lookup tables.
- Module-map pruning has a documented correctness caveat for cross-top-level module map include hierarchies.
- `adjustFilenameForRelocatableAST` contains a FIXME about path separator/absolute path handling.
- Several comments note incomplete relocatable PCH support for chained PCH/module paths.
- Hash/signature semantics differ for implicit modules and standard C++ named modules, making cache invalidation behavior sensitive to options and touched-module tracking.
- Compression emits compressed buffer blobs without a visible fallback marker beyond record kind and uncompressed size, so reader compatibility depends on matching bitcode handling.

**Study notes:**
- Start with `WriteASTCore` to understand serialization order, then follow each `Write*` routine in that order.
- Treat every `Stream.EmitRecord*` call as part of the ABI-like AST file format; matching reader code must agree exactly.
- For module behavior, track `WritingModule`, `BuildingImplicitModule`, `GeneratingReducedBMI`, `isWritingStdCXXNamedModules()`, and `isWritingStdCXXHeaderUnit()`.
- For lazy deserialization, focus on offset tables: `TYPE_OFFSET`, `DECL_OFFSET`, `SOURCE_LOCATION_OFFSETS`, `MACRO_OFFSET`, `IDENTIFIER_OFFSET`, `SELECTOR_OFFSETS`, submodule metadata, and preprocessing entity offsets.
- For path reproducibility/cache behavior, inspect `IncludeTimestamps`, content hashing, `ModulesHashContent`, `ValidateASTInputFilesContent`, VFS usage collection, and `BaseDirectory` relocation.

## `sources/llvm-project/clang/lib/Serialization/ASTReader.cpp`

This chunk implements much of Clang `ASTReader`’s lazy deserialization machinery for AST/PCH/module files. It covers preprocessed entities, types and type locations, declarations, identifiers, macros, selectors, Sema restoration, pending deserialization fixups, diagnostics/ODR handling, OpenMP clause deserialization, OpenACC clause deserialization, and module-name hashing.

Important symbols and responsibilities:

- `ASTReader::findPreprocessedEntity`, `findPreprocessedEntitiesInRange`, `isPreprocessedEntityInFileID`: locate serialized preprocessor entities by source location and module offset maps.
- `ReadPragmaDiagnosticMappings`: restores diagnostic state transitions, pragma push stacks, and module-specific diagnostic behavior.
- `ASTReader::GetType`, `readTypeRecord`, `translateTypeIDToIndex`, `getGlobalTypeID`: core type-ID translation and lazy `QualType` loading.
- `TypeLocReader`: visitor that reconstructs source-location payloads for every visible `TypeLoc` kind in this chunk.
- `ASTReader::GetDecl`, `GetExistingDecl`, `getGlobalDeclID`, `getPredefinedDecl`: declaration-ID translation and lazy declaration materialization.
- `CompleteRedeclChain`, `LoadExternalSpecializations`, `FindExternalLexicalDecls`, `FindExternalVisibleDeclsByName`: name lookup, redeclaration completion, and template specialization loading.
- `InitializeSema` / `UpdateSema`: reconnects reader state to `Sema`, restoring pragma state, OpenCL features, preloaded decls, CUDA/RISC-V pragma flags, and imported module visibility.
- Identifier/macro/selector APIs: `DecodeIdentifierInfo`, `getMacro`, `DecodeSelector`, `ReadMethodPool`, `getIdentifiers`.
- `finishPendingActions` and `FinishedDeserializing`: central deferred-work drain for declarations, macros, contexts, updates, definitions, lazy bodies, ODR merge checks, and consumer callbacks.
- `diagnoseOdrViolations`: forces enough lazy loading to emit richer ODR diagnostics for records, functions, enums, Objective-C interfaces/protocols.
- `OMPClauseReader` and `ASTRecordReader::readOMPClause`: reconstruct OpenMP clause AST nodes from serialized records.
- `ASTRecordReader::readOpenACCClause`: reconstructs OpenACC clause AST nodes and clause-specific recipe payloads.

Dependencies visible in the chunk are broad Clang/LLVM internals: `ASTContext`, `SourceManager`, `Preprocessor`, `Sema`, `DiagnosticsEngine`, `ModuleFile`, `ModuleManager`, bitstream cursors, `IdentifierTable`, `DeclContext`, Objective-C method pools, OpenMP/OpenACC AST classes, and numerous generated `.def`/`.inc` tables for predefined types and clauses.

Integration role: this file is a major bridge between serialized AST/module bitstreams and live Clang AST/Sema structures. It preserves laziness by translating IDs and reading records on demand, then performs deferred fixups once recursive deserialization unwinds. It also feeds declarations to `ASTConsumer`, rehydrates compiler state after PCH/module import, and supports tooling queries over comments, input files, identifiers, selectors, declarations, and source ranges.

Risks and sharp edges:

- Serialized record layouts are order-sensitive; many readers assume exact field ordering and use raw `readInt`, `readBool`, and unchecked enum casts.
- Several paths rely on `assert` for corruption detection, so release builds may have less defensive validation.
- Lazy loading can invalidate lookup iterators, reflected by defensive copying in specialization loading.
- `finishPendingActions` is complex and reentrant-sensitive; incorrect ordering could break redeclaration chains, type deduction propagation, macro histories, or lazy body assignment.
- Module/PCH ID remapping depends on `ModuleOffsetMap`, transitive import indices, predefined-ID ranges, and bit packing into 64-bit IDs.
- OpenMP/OpenACC clause readers must stay synchronized with their corresponding writers and AST class storage layouts.

Study notes:

- Start with ID translation helpers before studying higher-level loading: type, decl, identifier, macro, selector, and submodule IDs all have similar but distinct encodings.
- Treat `StartedDeserializing` / `FinishedDeserializing` / `finishPendingActions` as the lifecycle backbone.
- Compare each `TypeLocReader` and `OMPClauseReader` visitor with its writer-side serialization code when changing fields.
- The code distinguishes PCH, implicit modules, explicit modules, and prefix ASTs in several places; diagnostic and lookup semantics differ by module kind.
- ODR diagnostics are intentionally delayed until enough definitions and bodies are loaded to produce actionable errors.

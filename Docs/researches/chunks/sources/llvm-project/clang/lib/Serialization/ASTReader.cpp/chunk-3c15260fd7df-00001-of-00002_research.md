## `sources/llvm-project/clang/lib/Serialization/ASTReader.cpp`

Partial file implements Clang’s AST/PCH/PCM reader: it validates serialized configuration, opens bitstream blocks, wires lazy lookup tables, maps local IDs to global IDs, and lazily deserializes source locations, identifiers, macros, submodules, declarations, preprocessing records, and module metadata.

Important symbols and flow:
- `ChainedASTReaderListener` forwards validation/visitation callbacks to two listeners.
- `PCHValidator` and `SimplePCHValidator` compare serialized options against the current compiler invocation.
- `checkLanguageOptions`, `checkCodegenOptions`, `checkTargetOptions`, `checkDiagnosticMappings`, `checkPreprocessorOptions`, and `checkModuleCachePath` enforce compatibility for PCH/module reuse.
- Lookup traits such as `ASTIdentifierLookupTrait`, `ASTSelectorLookupTrait`, `ASTDeclContextNameLookupTrait`, `ModuleLocalNameLookupTrait`, `LazySpecializationInfoLookupTrait`, and `HeaderFileInfoTrait` decode on-disk hash-table entries.
- Main load path is `ASTReader::ReadAST` -> `ReadASTCore` -> `ReadControlBlock` -> `ReadASTBlock`, followed by context/sema initialization and deferred visibility/import processing.
- `ReadSourceManagerBlock`, `ReadSLocEntry`, `readSLocOffset`, and `getSLocEntryID` lazily load source-location entries and embedded buffers, including zlib/zstd-compressed buffer blobs.
- Macro handling is split across `ReadMacroRecord`, `ReadDefinedMacros`, `resolvePendingMacro`, and identifier-side pending macro registration.
- Module handling includes relocation checks, module map validation, import traversal, submodule lazy loading via `getSubmodule`, visibility updates via `makeModuleVisible`, and extension metadata via `ReadExtensionBlock`.

Dependencies are broad and central to Clang: AST/Sema/Lex/Basic components, `ModuleManager`, `ModuleCache`, `PCHContainerReader`, `FileManager`, `SourceManager`, `DiagnosticsEngine`, LLVM bitstream APIs, endian helpers, compression, ADTs, and serialized record enums from `ASTBitCodes`.

Integration role:
- Acts as an `ExternalASTSource`/external provider for lazy AST, preprocessor, header-search, and source-manager data.
- Connects serialized module files to live `ASTContext`, `Preprocessor`, `HeaderSearch`, `ModuleMap`, and optionally `Sema`.
- Performs cache correctness checks before accepting AST files: version, repository branch, target triple/ABI/features, module cache path, diagnostic policy, input file size/mtime/content hash, and module map identity.

Risks and sharp edges:
- Many malformed-bitstream paths return hard failures; several FIXME comments note dropped `llvm::Error`s via `consumeError`.
- Compatibility behavior changes depending on module kind, load capabilities, validation-disabling flags, build-session validation, and whether differences are considered compatible.
- Input-file validation has nuanced exceptions for overridden/transient files, standard C++ modules, content hashing, and module cache finalization.
- Lazy lookup tables store raw blob pointers into module buffers, so module lifetime and finalization order matter.
- ID remapping is subtle: local/global decl, selector, identifier, submodule, macro, source-location, and preprocessed-entity spaces all have independent offset maps.

Study notes:
- Read this with `ASTBitCodes.h`, `ModuleFile.h`, `ModuleManager`, and the writer-side format nearby.
- Track control-block validation separately from AST-block lazy data setup.
- For debugging stale modules, focus on `ReadControlBlock`, `getInputFile`, `ReadModuleMapFileBlock`, and `getModuleForRelocationChecks`.
- For lazy name/macro behavior, follow `ASTIdentifierLookupTrait::ReadData`, `updateOutOfDateIdentifier`, and `resolvePendingMacro`.
- Chunk ends mid-`ReadPreprocessedEntity`, so preprocessing-detail deserialization is only partially visible here.

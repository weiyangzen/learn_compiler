## `sources/llvm-project/clang/include/clang/Serialization/ASTReader.h`
- Purpose: declares Clang’s main AST/PCH/module deserializer. `ASTReader` is the central bridge from serialized bitstream state into live `ASTContext`, `Preprocessor`, `Sema`, source-manager state, name lookup tables, macro history, and module visibility.
- Important symbols: `ASTReaderListener` is the validation / metadata callback interface for control-block reads; `ChainedASTReaderListener` composes listeners; `PCHValidator` and `SimpleASTReaderListener` are concrete validation strategies; `ASTReader::ASTReadResult` defines failure classes (`Missing`, `OutOfDate`, `VersionMismatch`, `ConfigurationMismatch`, etc.); `VisibleLookupBlockOffsets` / `LookupBlockOffsets` encode delayed lookup storage offsets.
- Core state: the class holds many lazily-populated caches and ID maps (`TypesLoaded`, `DeclsLoaded`, `IdentifiersLoaded`, `MacrosLoaded`, `SubmodulesLoaded`, `SelectorsLoaded`) plus global-to-owning-module maps using `ContinuousRangeMap`. It also tracks deferred merge/update work (`DeclUpdateOffsets`, `PendingUpdateRecords`, ODR-merge failure maps, pending redecl chains, pending visible updates, pending deduced types, pending bodies).
- Dependencies: inherits from several external-source interfaces (`ExternalPreprocessorSource`, `ExternalSemaSource`, `IdentifierInfoLookup`, `ExternalSLocEntrySource`, `ExternalSubmoduleSource`, etc.), and directly depends on `ModuleManager`, `ModuleFile`, `PCHContainerReader`, `SourceLocationEncoding`, bitstream cursors, and frontend subsystems (`ASTContext`, `Preprocessor`, `Sema`, `SourceManager`, `DiagnosticsEngine`).
- Integration role: this header shows that deserialization is intentionally lazy and multi-domain. `ReadAST`, `ReadControlBlock`, `ReadASTBlock`, lookup-table readers, source-location translators, `makeModuleVisible`, and the many `Read*` hooks feed incremental information back into parser/sema/codegen consumers while maintaining module-chain consistency.
- Risks: the class is highly stateful and reentrancy-sensitive. Comments explicitly warn that `TranslateSourceLocation` is not re-enterable, update application order matters, and delayed namespace/update handling exists to avoid recursive-load inconsistencies. Many invariants rely on correct ID-space translation and “pending” queues being drained in the right phase.
- Study notes: useful focal points are the ID translation helpers (`getGlobalDeclID`, `translate*IDToIndex`), delayed update machinery, source-location translation, and the separation between lexical lookup, visible lookup, module-local lookup, and TU-local lookup.

## `sources/llvm-project/clang/include/clang/Serialization/ASTRecordReader.h`
- Purpose: defines `ASTRecordReader`, a thin structured reader over `ASTReader::RecordData` for decoding one serialized record at a time.
- Important symbols: `readRecord` resets state from a `BitstreamCursor`; `Idx` tracks the current field position; convenience readers cover core serialized entities: decls, types, selectors, identifiers, statements, source locations/ranges, template arguments, attrs, OpenMP/OpenACC payloads, and numeric values.
- Dependencies: wraps `ASTReader` and a `serialization::ModuleFile`; inherits `serialization::DataStreamBasicReader<ASTRecordReader>` from `AbstractBasicReader`, so low-level scalar/template decoding comes from the generic AST streaming layer while this class supplies Clang-specific object reconstruction.
- Integration role: this is the ergonomic decoding surface used by deserializer implementations elsewhere. It centralizes “advance index and map local IDs through `ASTReader`” logic so decl/type readers do not manipulate raw record vectors directly.
- Risks: correctness depends on strict record layout agreement with `ASTRecordWriter` / `ASTWriter`. Most methods are positional and unchecked beyond raw bounds; consuming fields in the wrong order will silently corrupt subsequent reads.
- Study notes: compare this API with `ASTRecordWriter`; the pairing reveals the wire format vocabulary Clang considers stable at the AST-serialization layer.

## `sources/llvm-project/clang/include/clang/Serialization/ASTRecordWriter.h`
- Purpose: defines `ASTRecordWriter`, the per-record serializer counterpart to `ASTRecordReader`.
- Important symbols: `Emit` writes a record then queued substatements; `EmitStmt` writes substatements first; `AddOffset` records bit-offset fields that are rewritten relative to the record in `PrepareToEmit`; `StmtsToEmit` and `OffsetIndices` implement deferred substatement emission and relative-offset patching.
- Dependencies: wraps `ASTWriter`, reuses `DataStreamBasicWriter<ASTRecordWriter>`, and delegates most object-ID encoding to `ASTWriter` (`AddDeclRef`, `AddTypeRef`, `AddIdentifierRef`, `AddSelectorRef`, `AddSourceLocation`, `AddPath`, etc.).
- Integration role: provides the structured “write fields into one record” layer used by higher-level AST serialization code. It isolates record-local concerns from whole-file concerns such as global ID assignment or block layout.
- Risks: relative offset handling is easy to misuse; `PrepareToEmit` asserts stored offsets precede the current record. Statement queue ordering is also subtle because `Emit` and `EmitStmt` differ in when substatements flush.
- Study notes: pay attention to the API symmetry with `ASTRecordReader`, especially for complex payloads like template argument locations, qualifiers, attrs, and OpenMP/OpenACC nodes.

## `sources/llvm-project/clang/include/clang/Serialization/ASTWriter.h`
- Purpose: declares Clang’s AST/PCH/module serializer. `ASTWriter` converts live frontend state into the bitstream format that `ASTReader` consumes.
- Important symbols: the class tracks per-entity ID spaces (`DeclIDs`, `TypeIdxs`, `IdentifierIDs`, `MacroIDs`, `SelectorIDs`, submodule IDs), on-disk offsets (`DeclOffsets`, `TypeOffsets`, `IdentifierOffsets`, `SelectorOffsets`), queued declarations/types to emit (`DeclTypesToEmit`), and post-serialization metadata such as signatures and block ranges.
- Core writer features: control-block writing, source-manager/preprocessor/header-search serialization, decl/type emission, lookup-table generation, specialization/update blocks, pragma/OpenCL/CUDA/OpenMP/OpenACC state emission, and module-file-extension emission. Reduced BMI support is visible via `GeneratingReducedBMI`, delayed namespaces, lazy updates, and `CanElideDeclDef`.
- Dependencies: depends on `ASTReader` when chaining, `ModuleCache`, `PCHContainerOperations`, `SourceLocationEncoding`, and many frontend subsystems. It also implements `ASTDeserializationListener` and `ASTMutationListener`, so it observes both imported state and live AST mutations to accumulate updates.
- Integration role: this is the producer half of the serialization protocol. `PCHGenerator`, `CXX20ModulesGenerator`, and `ReducedBMIGenerator` wrap it as `SemaConsumer`s for emitting PCHs/modules during compilation.
- Risks: many invariants depend on stable ID allocation and correct distinction between local, imported, predefined, emitted, and elided entities. Reduced BMI adds another axis of complexity through lazy updates and intentionally omitted definitions. Chained-PCH/module-update logic is especially fragile.
- Study notes: the most important conceptual split is between “discover/assign IDs” and “actually emit blocks.” Also note how mutation-listener callbacks seed deferred update records instead of forcing immediate rewrites.

## `sources/llvm-project/clang/include/clang/Serialization/CMakeLists.txt`
- Purpose: build configuration for generated serialization support around attributes.
- Important configuration: two `clang_tablegen` invocations generate `AttrPCHRead.inc` and `AttrPCHWrite.inc` from `../Basic/Attr.td`, using the include root two directories up.
- Dependencies: requires TableGen support and the shared attribute definitions in `Attr.td`.
- Integration role: these generated `.inc` files are part of the serialization ABI between AST writer/reader and Clang attribute definitions; adding or changing serializable attrs flows through this build rule.
- Risks: serialization support for attributes is partly generated, so debugging reader/writer issues requires checking both handwritten code and these emitted include files.
- Study notes: this file identifies attributes as a schema-driven part of the AST serialization format rather than purely manual code.

## `sources/llvm-project/clang/include/clang/Serialization/ContinuousRangeMap.h`
- Purpose: small specialized container mapping contiguous integer ranges to values, used heavily for serialized ID / offset ownership lookups.
- Important symbols: `insert` requires monotonic key insertion; `insertOrReplace` allows replacement at an existing stop; `find(K)` returns the last stop whose key is `<= K`, which corresponds to the containing range. `Builder` permits unsorted accumulation followed by sort/unique on destruction.
- Dependencies: uses `llvm::SmallVector`, `llvm::lower_bound`, `llvm::upper_bound`, and `llvm::sort` / `unique`.
- Integration role: the data structure appears throughout serialization headers for global-bit-offset, selector, submodule, and source-location ownership maps. Its semantics match the “piecewise-constant mapping by start offset” model common in serialized module chains.
- Risks: API is intentionally narrow. `insert` assumes sorted, strictly increasing keys; misuse trips assertions or produces wrong range ownership. `Builder` currently tolerates duplicate `0 -> 0` style entries per the FIXME, which is a known cleanliness gap.
- Study notes: understand this as a stop-table rather than a general interval map; that makes lookups cheap and representation compact.

## `sources/llvm-project/clang/include/clang/Serialization/GlobalModuleIndex.h`
- Purpose: declares a global identifier index spanning multiple module files in one module-cache subdirectory.
- Important symbols: `GlobalModuleIndex::ModuleInfo` stores module filename, size, mtime, direct dependencies, and later-resolved `ModuleFile *`; `readIndex` / `writeIndex` load and build the index; `lookupIdentifier` returns a `HitSet` of modules containing a name.
- Dependencies: uses a lazily-held `MemoryBuffer`, an opaque identifier hash table, `serialization::ModuleFile`, `FileManager`, and `PCHContainerReader`.
- Integration role: this is a performance accelerator and discovery aid for module lookup. The comments explicitly position it as answering “which modules know about identifier X?” including modules not yet imported into the current translation.
- Risks: index staleness is built into the design. The class tracks unresolved modules and supports gaps in its module vector because cache contents can change after the index was built.
- Study notes: the opaque `IdentifierIndex` and `createIdentifierIterator()` hint that the real on-disk format lives in implementation files; here the key takeaway is the high-level contract and stale-index tolerance.

## `sources/llvm-project/clang/include/clang/Serialization/InMemoryModuleCache.h`
- Purpose: declares process-local shared storage for PCM buffers so all cooperating compiler instances see a consistent view of implicitly-built modules.
- Important symbols: `PCM` stores the buffer, reported size/mtime, and `IsFinal`; `State` models lifecycle as `Unknown -> Tentative -> ToBuild -> Final`; methods such as `addPCM`, `addBuiltPCM`, `tryToDropPCM`, `finalizePCM`, `lookupPCM`, `isPCMFinal`, and `shouldBuildPCM` enforce that state machine.
- Dependencies: uses `llvm::MemoryBuffer`, `llvm::StringMap`, and intrusive reference counting.
- Integration role: this is the in-process complement to on-disk module-cache coordination. `ModuleCache`, `ASTReader`, `ASTWriter`, and `ModuleManager` are expected to share one instance.
- Risks: correctness depends on monotonic state transitions. The comments explicitly encode preconditions/postconditions; violating them could let one compiler instance use stale or failed PCMs while another is rebuilding them.
- Study notes: this header is valuable for understanding how Clang avoids inconsistent module reads during a single process’s module-build graph.

## `sources/llvm-project/clang/include/clang/Serialization/ModuleCache.h`
- Purpose: declares the abstract module-cache interface used by serialization and implicit module builds.
- Important symbols: `getDirectoryPtr` canonicalizes module-cache identity; `getLock`, `getModuleTimestamp`, `updateModuleTimestamp`, `maybePrune`, `write`, and `read` abstract filesystem/cache operations; `getInMemoryModuleCache` exposes the shared process-local view. Free functions provide shared implementations and a factory (`createCrossProcessModuleCache`).
- Dependencies: depends on `InMemoryModuleCache`, LLVM filesystem IDs, advisory locks, and memory buffers.
- Integration role: separates AST serialization logic from storage policy. `ModuleManager` and `ASTWriter` can read/write PCM content and timestamps without embedding platform-specific cache management.
- Risks: cache semantics matter for correctness under concurrent implicit-module builds. The TODOs show this surface is still evolving, especially around validation locks and abstracted freshness checks.
- Study notes: the type `ModuleCacheDirectory` is intentionally opaque; pointer identity, not string spelling, represents a cache directory.

## `sources/llvm-project/clang/include/clang/Serialization/ModuleFile.h`
- Purpose: defines `serialization::ModuleFile`, the in-memory descriptor for one loaded AST/PCH/module file.
- Important symbols: `ModuleKind` distinguishes implicit/explicit/prebuilt modules vs PCH/preamble/main-file modes. `InputFileInfo`, `InputFile`, `Change`, and `InputFilesValidation` model serialized input-file metadata and validation outcomes.
- Core state: the class stores module identity and provenance (`FileName`, `FileKey`, `ModuleName`, base directories, signatures, timestamps), bitstream cursors/offset tables for each block (input files, source manager, identifiers, macros, preprocessing detail, header search, submodules, selectors, decls, types), and dependency edges (`ImportedBy`, `Imports`, `TransitiveImports`).
- Dependencies: relies on `FileManager`, `Module`, `ContinuousRangeMap`, `ModuleFileExtension`, LLVM bitstream facilities, and many serialization-specific offset/ID types.
- Integration role: `ASTReader` and `ModuleManager` use this as the canonical per-module storage object. It is the anchor for translating local serialized IDs into global ID spaces and for navigating block-local cursors during lazy deserialization.
- Risks: this object exposes many low-level raw pointers into mapped buffer data (`IdentifierOffsets`, `MacroOffsets`, `DeclOffsets`, etc.), so lifetime and format correctness are critical. The many base-ID/base-offset fields show how easy it is to corrupt cross-module translation if one table is misread.
- Study notes: read this alongside `ASTReader` and `ModuleManager`; it explains what persistent state the reader keeps per loaded module and why so many maps in `ASTReader` are keyed by `ModuleFile *`.

## `sources/llvm-project/clang/include/clang/Serialization/ModuleFileExtension.h`
- Purpose: declares the extensibility mechanism for custom data blocks inside module/PCH files.
- Important symbols: `ModuleFileExtensionMetadata` names/version-tags an extension block; `ModuleFileExtension` is the abstract RTTI-enabled extension definition; `hashExtension` optionally contributes extension presence/version to module hashing; `createExtensionWriter` / `createExtensionReader` produce per-file writer/reader objects.
- Dependencies: uses LLVM extensible RTTI, hash builders, MD5, bitstream cursors/writers, and frontend types `ASTReader`, `ASTWriter`, `Sema`, `serialization::ModuleFile`.
- Integration role: lets external or optional Clang subsystems piggyback on the main serialization container without changing core block formats, while still participating in compatibility/versioning.
- Risks: extension compatibility is partly delegated to the extension itself. If `hashExtension` is omitted for materially incompatible data, two incompatible module files could look cache-compatible.
- Study notes: the metadata contract (`BlockName`, versions, `UserInfo`) is the key schema surface; actual payload format is extension-defined.

## `sources/llvm-project/clang/include/clang/Serialization/ModuleManager.h`
- Purpose: declares the module-loading manager used by `ASTReader` to own and traverse loaded `ModuleFile`s.
- Important symbols: `AddModuleResult` classifies load outcomes (`AlreadyLoaded`, `NewlyLoaded`, `Missing`, `OutOfDate`) and carries detailed stale-file evidence (`Changes`, validation status, signature error). `ModuleManager` stores the load chain, PCH chain, roots, dedup map, visitation order, and optional `GlobalModuleIndex`.
- Dependencies: uses `FileManager`, `ModuleCache`, `PCHContainerReader`, `HeaderSearch`, `ModuleFile`, and `GlobalModuleIndex`.
- Integration role: centralizes deduplication, cache freshness/signature checks, module graph ownership, and graph traversal. The `visit` API is explicitly shaped for lookup operations over dependency DAGs, with short-circuiting support and optional pruning via global-index hits.
- Risks: module identity is subtle; deduplication uses `ModuleFileKey`, `makeKey`, and canonicalized cache-directory identity. Out-of-date detection combines size/mtime/signature logic, so mismatches here could silently reuse wrong modules or rebuild too aggressively.
- Study notes: `VisitState` is a small performance detail worth noticing; traversal reuse is optimized to avoid repeated malloc traffic.

## `sources/llvm-project/clang/include/clang/Serialization/ObjectFilePCHContainerReader.h`
- Purpose: declares a `PCHContainerReader` that extracts serialized AST payloads from object-file containers (COFF/ELF/Mach-O).
- Important symbols: `getFormats()` advertises supported container formats; `ExtractPCH()` returns the wrapped AST bitstream from a `MemoryBufferRef`.
- Dependencies: subclasses `PCHContainerReader`.
- Integration role: provides container unwrapping so the rest of serialization can operate on raw AST payloads independent of whether the module/PCH was stored as a plain file or inside an object container.
- Risks: this layer is format boundary code; any extraction mismatch affects the whole deserialization path. The header intentionally hides all object-format details in implementation.
- Study notes: pair with `PCHContainerOperations.h` to see where this reader gets registered and selected.

## `sources/llvm-project/clang/include/clang/Serialization/PCHContainerOperations.h`
- Purpose: defines abstract interfaces for wrapping and unwrapping serialized ASTs, plus built-in raw container implementations and a registry.
- Important symbols: `PCHBuffer` holds output signature/data/completion flag; `PCHContainerWriter` creates an `ASTConsumer` wrapper around `PCHGenerator`; `PCHContainerReader` extracts AST payloads; `RawPCHContainerWriter`/`RawPCHContainerReader` implement pass-through storage; `PCHContainerOperations` registers and looks up format handlers.
- Dependencies: uses `Module`, `ASTConsumer`, `CompilerInstance`, LLVM raw streams, and memory-buffer references.
- Integration role: decouples AST serialization from outer file/container format. `ASTWriter` produces raw AST bytes; container operations decide how those bytes are persisted or extracted.
- Risks: the registry maps multiple format strings to a reader, and `registerReader` asserts at least one format. Misregistration would fail late during module loading.
- Study notes: the constructor auto-registering raw handlers means “raw” is the baseline serialization format even when object-file containers are also available.

## `sources/llvm-project/clang/include/clang/Serialization/SerializationDiagnostic.h`
- Purpose: thin convenience header re-exporting serialization-specific diagnostic IDs by including `clang/Basic/DiagnosticSerialization.h`.
- Dependencies: only the diagnostic-definition header.
- Integration role: provides a stable include point for serialization code that needs serialization diagnostics without pulling the lower-level path explicitly.
- Risks: none visible here; this is effectively an alias header.
- Study notes: useful mainly as an include-graph waypoint.

## `sources/llvm-project/clang/include/clang/Serialization/SourceLocationEncoding.h`
- Purpose: defines a compact serialized encoding for `SourceLocation` values that can reference either the current module file or another module file without making the current module depend on raw imported offsets.
- Important symbols: `SourceLocationEncoding::encode` and `decode`; `RawLocEncoding` is `uint64_t`. Encoding layout is documented as module-file index plus location offset plus macro bit rotation.
- Dependencies: uses `SourceLocation` and LLVM bit helpers.
- Integration role: this is a core ABI detail for source-location stability across modules. The comments explain the design goal: avoid recompiling dependents when unrelated line shifts occur in upstream module units.
- Risks: the implementation currently asserts `BaseModuleFileIndex < (1 << 16)` while comments describe a 32-bit field for module-file index; that mismatch is worth checking in implementation and consumers. Encoding also assumes imported offsets are relative to a base offset and that local locations can exploit smaller VBR-friendly values.
- Study notes: the “rotate macro bit to low bit” trick is the main compression insight; study this alongside `ASTReader::ReadSourceLocation` and `ASTWriter::getRawSourceLocationEncoding`.

## `sources/llvm-project/clang/include/clang/Serialization/TypeBitCodes.def`
- Purpose: x-macro table mapping AST type classes to stable serialized bitcode record IDs.
- Important symbols: each `TYPE_BIT_CODE(TypeClass, ENUM_NAME, NumericCode)` entry defines the wire-format code for a type node; examples include `Pointer`, `FunctionProto`, `TemplateSpecialization`, `Auto`, `Atomic`, `BitInt`, HLSL-specific types, and newer sugar/attribute forms.
- Dependencies: meant to be included by code that defines `TYPE_BIT_CODE`.
- Integration role: this file is part of the serialization schema. Stable numeric assignments are important for reader/writer compatibility across implementations that consume these definitions.
- Risks: renumbering or reusing codes would break AST bitstream compatibility. The presence of many language-extension-specific entries shows format growth pressure.
- Study notes: treat this as an ABI manifest, not ordinary source logic.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Checkers/BuiltinCheckerRegistration.h`
- Purpose: declares registration predicates/functions for built-in Static Analyzer checkers generated from TableGen metadata.
- Important symbols: defines `GET_CHECKERS`, includes `clang/StaticAnalyzer/Checkers/Checkers.inc`, and expands `CHECKER(...)` into `register<Class>` and `shouldRegister<Class>` declarations.
- Dependencies: depends on generated `Checkers.inc` and `CommonBugCategories.h`.
- Integration role: this is the C++ declaration surface between TableGen-emitted checker inventories and the checker-manager implementation.
- Risks: generated-header coupling is strong; mismatches between `Checkers.inc` shape and this macro contract would break registration compilation.
- Study notes: this header is almost entirely a macro gateway; the real checker inventory lives in `.td` inputs.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Checkers/CMakeLists.txt`
- Purpose: build rule for generating the static analyzer checker registry metadata.
- Important configuration: `clang_tablegen(Checkers.inc -gen-clang-sa-checkers SOURCE Checkers.td TARGET ClangSACheckers)`.
- Dependencies: depends on `Checkers.td` and the `-gen-clang-sa-checkers` TableGen backend.
- Integration role: produces the generated file consumed by `BuiltinCheckerRegistration.h` and likely other checker-registration code.
- Risks: checker registration behavior is partly generated; editing checker metadata without regenerating this target will leave the C++ side stale.
- Study notes: this is the build-system counterpart to the analyzer checker schema.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Checkers/CheckerBase.td`
- Purpose: foundational TableGen schema for Static Analyzer checker/package metadata and option definitions.
- Important symbols: `CmdLineOptionTypeEnum` (`Integer`, `String`, `Boolean`), `DevelopmentStageEnum` (`InAlpha`, `Released`), `HiddenEnum`, `CmdLineOption`, `Package`, `ParentPackage`, `HelpText`, `DocumentationEnum`, `Checker`, `CheckerOptions`, `Dependencies`, `WeakDependencies`, and `Hidden`.
- Dependencies: standalone TableGen definitions, with comments noting emitter expectations in `ClangSACheckersEmitter.cpp`.
- Integration role: this file defines the declarative schema from which analyzer checker registry/help/option metadata is generated. Strong dependencies model enablement and evaluation order for modeling checkers; weak dependencies model preferred diagnostic ordering.
- Risks: because the schema is consumed by a specific emitter, enum width/layout changes require synchronized emitter updates. Comments explicitly call that out for option types.
- Study notes: the strong-vs-weak dependency distinction is the most semantically important detail here; it affects both registration rules and user-facing diagnostic precedence.

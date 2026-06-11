## `sources/llvm-project/clang/tools/libclang/CIndexCXX.cpp`
- Purpose: exposes libclang C APIs for C++-specific cursor/type queries: base classes, methods, access specifiers, template cursor kinds, and specialization origin lookup.
- Important symbols: `clang_isVirtualBase`, `clang_visitCXXBaseClasses`, `clang_visitCXXMethods`, `clang_getCXXAccessSpecifier`, `clang_getTemplateCursorKind`, `clang_getSpecializedCursorTemplate`.
- Dependencies: bridges `CXCursor`/`CXType` to Clang AST nodes via `cxcursor::getCursorDecl`, `getCursorCXXBaseSpecifier`, `clang_getTypeDeclaration`, and C++ AST classes like `CXXRecordDecl`, `TemplateDecl`, `ClassTemplateSpecializationDecl`.
- Integration role: thin adapter layer from stable C ABI to C++ AST semantics; callbacks surface AST iteration without exposing C++ containers.
- Risks: many APIs silently return false/null-ish values on invalid or incomplete declarations; `clang_visitCXXBaseClasses`/`Methods` require a definition, so forward declarations produce no traversal; template-specialization logic mixes several declaration kinds and is easy to regress.
- Study notes: follow how `CXCursor_CXXBaseSpecifier` is encoded in `CXCursor.cpp`; compare specialization handling here with USR/indexing code to see how template identity is normalized elsewhere.

## `sources/llvm-project/clang/tools/libclang/CIndexCodeCompletion.cpp`
- Purpose: implements libclang’s code-completion API, from exposing `CXCompletionString` chunks up to running `ASTUnit::CodeComplete`.
- Important symbols: chunk accessors (`clang_getCompletionChunkKind/Text/...`), `AllocatedCXCodeCompleteResults`, `getContextsForContextKind`, `CaptureCompletionResults`, `clang_codeCompleteAt_Impl`, `clang_sortCodeCompletionResults`.
- Dependencies: `clang::CodeCompleteConsumer`, `CodeCompletionString`, `Sema`, `ASTUnit`, `DiagnosticsEngine`, `SourceManager`, `FixItHint`, `CrashRecoveryContext`, and libclang wrappers like `CXStoredDiagnostic`, `cxloc`, `cxstring`.
- Integration role: owns result/dynamic memory outside TU lifetime, maps Clang completion context kinds to public `CXCompletionContext_*` flags, packages diagnostics/fix-its/container metadata for consumers.
- Risks: heavy manual ownership (`Results`, temp buffers, wrappers) and C-style casts; completion strings depend on allocators kept alive explicitly via `CachedCompletionAllocator`; crash recovery marks TU unsafe to free on failure; optional UDP logging path contains separate platform-specific behavior.
- Study notes: the most important path is `clang_codeCompleteAt` -> crash recovery -> `_Impl` -> `AST->CodeComplete` -> `CaptureCompletionResults::ProcessCodeCompleteResults`; sorting is purely typed-text based and intentionally stable.

## `sources/llvm-project/clang/tools/libclang/CIndexDiagnostic.cpp`
- Purpose: implements diagnostic retrieval/formatting for libclang translation units and code-completion results.
- Important symbols: `CXDiagnosticSetImpl`, `CXDiagnosticCustomNoteImpl`, `CXDiagnosticRenderer`, `cxdiag::lazyCreateDiags`, `clang_formatDiagnostic`, and the `clang_getDiagnostic*` / `clang_getChildDiagnostics` family.
- Dependencies: `ASTUnit` stored diagnostics, `DiagnosticNoteRenderer`, `StoredDiagnostic`, `LangOptions`, `cxloc` translation helpers, `CXString` creation helpers.
- Integration role: lazily materializes libclang-owned diagnostic trees from Clang stored diagnostics and preserves note nesting by switching `CurrentSet` during rendering.
- Risks: TU diagnostic cache can become stale after later AST-triggered errors, so `lazyCreateDiags(..., checkIfChanged=true)` must detect count mismatches; ownership is split between TU-managed sets and externally managed sets; formatting path depends on many nullable subqueries.
- Study notes: `emitDiagnosticMessage` handles non-stored notes by synthesizing `CustomNoteDiagnosticKind`; `clang_disposeDiagnostic` is intentionally a no-op because set ownership dominates individual diagnostics.

## `sources/llvm-project/clang/tools/libclang/CIndexDiagnostic.h`
- Purpose: declares the internal diagnostic object model used behind the C API.
- Important symbols: `CXDiagnosticSetImpl`, abstract `CXDiagnosticImpl`, concrete `CXStoredDiagnostic`, and `cxdiag::lazyCreateDiags`.
- Dependencies: `clang-c/Index.h` ABI types plus `StoredDiagnostic`, `LangOptions`, `std::unique_ptr`, `std::vector`.
- Integration role: provides the polymorphic bridge letting public `CXDiagnostic` handles represent stored diagnostics, loaded diagnostics, or synthetic notes with child-diagnostic trees.
- Risks: interface is ownership-sensitive; `isExternallyManaged` governs whether `clang_disposeDiagnosticSet` may delete a set; child diagnostics are mutable through protected `append`.
- Study notes: this header is central for understanding why many public diagnostic functions are simple virtual dispatch wrappers in `CIndexDiagnostic.cpp`.

## `sources/llvm-project/clang/tools/libclang/CIndexHigh.cpp`
- Purpose: implements higher-level search APIs such as “find references in file” and “find includes in file”.
- Important symbols: `getTopOverriddenMethods`, `FindFileIdRefVisitData`, `getFileSpellingLoc`, `findFileIdRefVisit`, `findMacroRefsInFile`, `findIncludesInFile`, `clang_findReferencesInFile`, `clang_findIncludesInFile`.
- Dependencies: `CursorVisitor`, `CXCursor` helpers, `ASTUnit`, `SourceManager`, Objective-C/C++ method override queries, preprocessing cursors.
- Integration role: walks AST/preprocessor regions constrained to a file and normalizes semantic identity for constructors, ObjC impl/interface pairs, and overridden methods so UI clients can highlight semantically-related occurrences.
- Risks: macro handling is conservative and explicitly skips macro-definition hits with uncertain expansion identity; selector-identifier handling for Objective-C is subtle; reference matching is semantic, not purely textual, so cursor construction details matter.
- Study notes: `getCanonical` here is domain-specific, not just AST canonical decl; the key flow is reference cursor normalization -> file-region visitor -> callback with translated source ranges.

## `sources/llvm-project/clang/tools/libclang/CIndexInclusionStack.cpp`
- Purpose: exposes inclusion-stack callbacks for translation units, including preamble/PCH-backed cases.
- Important symbols: internal `getInclusions` and public `clang_getInclusions`.
- Dependencies: `ASTUnit`, `SourceManager`, `SrcMgr::SLocEntry`, `PresumedLoc`, `cxloc`, `cxfile`.
- Integration role: traverses source-location entries, reconstructs include chains from `FileInfo::getIncludeLoc()`, and calls the user callback with the included file plus stack of include sites.
- Risks: preamble handling is special-cased and drops the bogus main-file include frame; loaded vs local SLoc traversal changes when using PCH or precompiled preamble, so omissions/regressions here affect tooling visibility.
- Study notes: this code is source-manager centric rather than AST-centric; understanding `local_sloc_entry_size`, `loaded_sloc_entry_size`, and `getPreambleFileID` explains the control flow.

## `sources/llvm-project/clang/tools/libclang/CIndexUSRs.cpp`
- Purpose: implements generation and construction of USRs (Unified Symbol Resolution strings) for declarations and selected Objective-C entities.
- Important symbols: `extractUSRSuffix`, `cxcursor::getDeclCursorUSR`, `clang_getCursorUSR`, and the `clang_constructUSR_ObjC*` helpers.
- Dependencies: `USRGeneration.h`, preprocessing record support for macros, `CXString` TU-backed buffers, `ASTUnit`/`SourceManager` for macro USRs.
- Integration role: provides stable symbol identity strings used across indexing, symbol graphs, and cross-reference features.
- Risks: declaration and macro paths use TU-managed string buffers, so lifetime depends on libclang string handling; only a subset of entity kinds have manual constructor helpers; `extractUSRSuffix` assumes `"c:"`-prefixed USRs for composition.
- Study notes: compare `clang_getCursorUSR` with `CXIndexDataConsumer::getEntityInfo`, which also uses `getDeclCursorUSR`; both rely on the same normalization point.

## `sources/llvm-project/clang/tools/libclang/CIndexer.cpp`
- Purpose: implements `CIndexer` resource/toolchain path discovery and invocation logging for parse/completion operations.
- Important symbols: `CIndexer::getClangResourcesPath`, `getClangToolchainPath`, platform-specific path discovery helpers, `LibclangInvocationReporter` ctor/dtor.
- Dependencies: OS APIs (`dladdr`, Windows module APIs, AIX `loadquery`), Clang `GetResourcesPath`, LLVM filesystem/path/YAML/MD5 utilities.
- Integration role: central process-level support object for libclang configuration, especially resource discovery and optional emission of structured invocation metadata.
- Risks: resource-path discovery is platform-fragile and can fatal-error if no path is found; reporter writes temp files containing argument lists and unsaved-file hashes, so privacy/logging behavior depends on `InvocationEmissionPath`.
- Study notes: the reporter intentionally deletes its temp file in the destructor, implying it is for short-lived observation by an external consumer rather than archival logs.

## `sources/llvm-project/clang/tools/libclang/CIndexer.h`
- Purpose: declares the internal libclang indexer configuration object and shared utility entry points.
- Important symbols: `CIndexer` fields for global opts/resource paths/preamble storage/invocation emission, `LibclangInvocationReporter`, `RunSafely`, `setThreadBackgroundPriority`, `PrintLibclangResourceUsage`, and `cxindex` macro helper declarations.
- Dependencies: public `clang-c/Index.h`, `PCHContainerOperations`, LLVM function refs, crash recovery forward declarations.
- Integration role: acts as shared state hung off `CXTranslationUnit`/index objects and as the declaration hub for cross-file libclang runtime utilities.
- Risks: this is a broad coupling point; many subsystems depend on these declarations, so ABI-invisible but source-visible changes ripple widely; resource and preamble storage settings influence parse/completion behavior globally per indexer.
- Study notes: pair this with `CIndexer.cpp` for implemented behavior and with callers like `CIndexCodeCompletion.cpp` for how opts are consumed.

## `sources/llvm-project/clang/tools/libclang/CLog.h`
- Purpose: declares a lightweight stderr logger gated by `LIBCLANG_LOGGING`.
- Important symbols: `cxindex::Logger`, `LogRef`, `Logger::make`, `getEnvVar`, `isLoggingEnabled`, `isStackTracingEnabled`, stream-style `operator<<` overloads, and `LOG_SECTION`/`LOG_FUNC_SECTION`.
- Dependencies: LLVM raw streams/`SmallString`, `CX*` public handle types, `FileEntryRef`, environment variables.
- Integration role: gives libclang C API entry points cheap optional tracing without paying much cost when disabled.
- Risks: logger emits on destruction, so lifetime/scoping determines output grouping; environment-variable caching means runtime changes after first access are ignored.
- Study notes: implementation is not shown here, but this header reveals the intended pattern: stack-local optional logger blocks around API calls.

## `sources/llvm-project/clang/tools/libclang/CMakeLists.txt`
- Purpose: builds `libclang` shared/static variants, enumerates source/header inputs, wires platform-specific export/version-script behavior, and installs headers/python bindings.
- Important configuration: `LIBCLANG_SOVERSION_ARG`, `SOURCES`, `LIBS`, `LIBCLANG_BUILD_STATIC`, `LLVM_EXPORTED_SYMBOL_FILE`, `USE_VERSION_SCRIPT`, `ENABLE_SHARED`, `ENABLE_STATIC`, `output_name`.
- Dependencies: many Clang libraries (`clangAST`, `clangFrontend`, `clangSema`, `clangUnifiedSymbolResolution`, etc.), optional `dl`, Python for export-list generation, linker version-script support.
- Integration role: this is the ABI/build contract for libclang; it controls symbol exports, output naming (`clang` vs `libclang`), header installation, and whether static/shared variants coexist.
- Risks: ABI/versioning is intentionally delicate; comments note historical inconsistency around `LIBCLANG_SOVERSION` vs `LIBCLANG_LIBRARY_VERSION`; platform-specific export handling can easily break downstream loading/linking.
- Study notes: for ABI/binary-tooling work, this file and `libclang.map` are the first places to inspect together.

## `sources/llvm-project/clang/tools/libclang/CXComment.cpp`
- Purpose: implements libclang APIs for traversing parsed comment ASTs and rendering comments/HTML/XML.
- Important symbols: `clang_Cursor_getParsedComment`, many `clang_Comment_*` accessors, and rendering helpers `clang_HTMLTagComment_getAsString`, `clang_FullComment_getAsHTML`, `clang_FullComment_getAsXML`.
- Dependencies: Clang comment AST classes (`Comment`, `TextComment`, `FullComment`, etc.), `CommentToXMLConverter`, cursor/TU helpers, `CXString`.
- Integration role: exposes documentation comments as structured nodes rather than raw text, and lazily attaches a `CommentToXMLConverter` to the translation unit for serialization.
- Risks: nearly every accessor returns null/empty for mismatched node kinds, so callers must branch carefully; conversion helpers mutate TU-owned `CommentToXML` cache and rely on TU validity.
- Study notes: the code is mostly a straightforward enum/class mapping layer; `clang_Cursor_getParsedComment` is the main bridge from declarations into comment AST.

## `sources/llvm-project/clang/tools/libclang/CXComment.h`
- Purpose: declares internal helpers for packing/unpacking `CXComment` handles.
- Important symbols: `createCXComment`, `getASTNode`, `getASTNodeAs<T>`, `getASTContext`, `getCommandTraits`.
- Dependencies: `CXTranslationUnit`, public documentation/index headers, `ASTContext`, `Comment.h`, `ASTUnit`.
- Integration role: keeps public comment handles as `(AST node pointer, TU)` pairs and centralizes safe casts/context lookup for `CXComment.cpp`.
- Risks: all helpers assume the translation unit remains alive; `getASTContext` dereferences the TU immediately, so null/invalid comments must be filtered before use.
- Study notes: very small but essential for understanding that comments are opaque wrappers over real Clang comment AST nodes.

## `sources/llvm-project/clang/tools/libclang/CXCompilationDatabase.cpp`
- Purpose: exposes the tooling compilation database C API over `clang::tooling::CompilationDatabase`.
- Important symbols: `clang_CompilationDatabase_fromDirectory`, `AllocatedCXCompileCommands`, getters/disposal functions for `CXCompileCommands` and `CXCompileCommand`.
- Dependencies: `clang::tooling::CompilationDatabase`, `CompileCommand`, `CXString`.
- Integration role: bridges JSON compilation databases to C clients, returning command arrays and per-command directory/filename/argv views.
- Risks: load failures print directly to `stderr`; returned strings reference internal `std::string` storage inside the wrapped objects, so object lifetime matters; mapped-source APIs are retained only as backward-compatible stubs.
- Study notes: this file is intentionally thin; most semantics come directly from `clang::tooling::CompilationDatabase`.

## `sources/llvm-project/clang/tools/libclang/CXCursor.cpp`
- Purpose: implements the encoding/decoding of `CXCursor` and many cursor-based libclang APIs.
- Important symbols: `MakeCXCursor*` overloads for attrs/decls/stmts/references/macros/includes, `getCursor*` unpackers, `getOverriddenCursors`, selector-identifier helpers, `getTypeRefCursor`, template-argument APIs, cursor-set APIs, `clang_getCursorCompletionString`, dynamic-call/receiver-type queries.
- Dependencies: extensive Clang AST coverage across declarations, statements, Objective-C/C++, templates, preprocessing entities, `ASTUnit`, `CodeCompletionResult`, `CXType`.
- Integration role: this is the core representation layer for libclang cursors; nearly every higher-level API depends on these constructors/unpackers to preserve semantic identity in the C ABI.
- Risks: heavy use of raw `void*` payload slots and cursor-kind-specific invariants; subtle encoding like selector index in `xdata` and “first in decl group” flag in `data[1]` can be easy to break; statement-to-cursor mapping is large and must track AST evolution.
- Study notes: start with `MakeCXCursor(const Decl*)`, `MakeCXCursor(const Stmt*)`, and `getCursorDecl/Expr/Stmt`; many other files assume these encodings exactly.

## `sources/llvm-project/clang/tools/libclang/CXCursor.h`
- Purpose: declares cursor construction/unpacking helpers and internal cursor utilities.
- Important symbols: all `MakeCXCursor*`/`getCursor*` declarations, `MacroExpansionCursor`, overridden-cursor pool APIs, selector helpers, `getTypeRefCursor`, `getDeclCursorUSR`, `isFirstInDeclGroup`.
- Dependencies: public `clang-c/Index.h`, `SourceLocation`, `PointerUnion`, forward declarations for the AST types encoded in cursor payloads.
- Integration role: defines the internal contract shared by libclang implementation files for how `CXCursor` represents AST and preprocessing entities.
- Risks: because the ABI handle is opaque to clients but not to libclang internals, source-level misuse of these helpers can corrupt cross-file assumptions without compiler help.
- Study notes: read alongside `CXCursor.cpp`; the header shows the breadth of cursor kinds libclang treats as first-class references.

## `sources/llvm-project/clang/tools/libclang/CXExtractAPI.cpp`
- Purpose: adds libclang APIs for building an `APISet` and generating symbol graph JSON for a USR or cursor.
- Important symbols: `LibClangExtractAPIVisitor`, `WalkupFromMostDerivedType`, `GenerateCXStringFromSymbolGraphData`, `clang_createAPISet`, `clang_getSymbolGraphForUSR`, `clang_getSymbolGraphForCursor`.
- Dependencies: ExtractAPI subsystem (`APISet`, `ExtractAPIVisitor`, `SymbolGraphSerializer`), AST declarations, target info, USR generation, LLVM JSON formatting.
- Integration role: gives C clients a path from TU/cursor identity to ExtractAPI symbol graph output, including ObjC implementation-only methods by explicitly visiting implementations.
- Risks: cursor-based path builds a temporary `APISet` and only walks the canonical decl plus declaration fragments, so missing dependent declarations would affect output completeness; JSON is serialized to a single duplicated string.
- Study notes: the custom visitor’s `VisitObjCImplementationDecl` is the main libclang-specific behavior beyond standard ExtractAPI traversal.

## `sources/llvm-project/clang/tools/libclang/CXFile.h`
- Purpose: tiny adapter between public `CXFile` and internal `FileEntryRef`.
- Important symbols: `cxfile::makeCXFile`, `cxfile::getFileEntryRef`.
- Dependencies: `clang-c/CXFile.h`, `clang::FileEntry.h`, `OptionalFileEntryRef`.
- Integration role: standardizes file-handle packing/unpacking for the rest of libclang; many APIs pass `CXFile` through this layer.
- Risks: stores `FileEntryRef::MapEntry*` inside `CXFile`, so correctness depends on the underlying file-manager map entry remaining valid.
- Study notes: simple but foundational; used pervasively in inclusion/reference/index callbacks.

## `sources/llvm-project/clang/tools/libclang/CXIndexDataConsumer.cpp`
- Purpose: implements the libclang indexing consumer that translates Clang indexing callbacks into the C indexing callback API.
- Important symbols: `IndexingDeclVisitor`, `CXIndexDataConsumer::handleDeclOccurrence`, `handleReference`, `handle*` methods for functions/tags/ObjC/templates/concepts, `ObjCProtocolListInfo`, `AttrListInfo`, `CXXBasesListInfo`, `getEntityInfo`, `getRefCursor`, `markEntityOccurrenceInFile`.
- Dependencies: Clang indexing APIs (`clang::index`), AST declarations/attrs/templates, `CXCursor`/`CXFile` helpers, diagnostics, `ASTUnit`, symbol info/USR generation.
- Integration role: this is the semantic translation hub for libclang indexing: it classifies declarations/references, assembles `CXIdx*Info` structures, tracks client containers/files/entities, suppresses duplicate refs when requested, and forwards diagnostics.
- Risks: behavior is stateful and policy-heavy: implicit-decl filtering, function-local suppression, reference de-duplication by file/entity, ObjC forward-decl special cases, and template/container normalization all affect callback output; many paths depend on `SourceLocation` being mappable to a real source file.
- Study notes: to understand indexing output, trace `handleDeclOccurrence` first, then `handleDecl`/`handleReference`, then helper normalization like `getEntityDecl`, `getEntityInfo`, and `getRefCursor`.

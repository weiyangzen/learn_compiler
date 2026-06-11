## `sources/llvm-project/clang/include/clang-c/Index.h`
Purpose: primary public `libclang` C API surface for parsing, indexing, traversing, querying, tokenizing, rewriting-related TU state, code completion, and symbol/type introspection without exposing Clang’s C++ internals. It is ABI-oriented: opaque handles (`CXIndex`, `CXTranslationUnit`, `CXTargetInfo`, `CXModule`, `CXRewriter` elsewhere) and POD structs/enums dominate.

Important symbols/configuration:
- Versioning macros: `CINDEX_VERSION_MAJOR 0`, `CINDEX_VERSION_MINOR 64`, encoded/stringified variants. This is the compatibility contract for consumers.
- Core lifecycle: `clang_createIndex`, `clang_createIndexWithOptions`, `clang_disposeIndex`, TU creation/parsing/saving/reparsing/disposal APIs.
- `CXIndexOptions` is a versioned struct keyed by `Size`; options include background thread priority policy, PCH handling, preamble storage path, and invocation logging path.
- Huge enum inventory defines stable integer identities for AST kinds and ABI-visible taxonomy: `CXCursorKind`, `CXTypeKind`, `CXCallingConv`, `CXTranslationUnit_Flags`, `CXCodeComplete_Flags`, `CXCompletionContext`, indexing roles/options, etc.
- Many APIs explicitly return sentinel/error values instead of exceptions: null cursors/types, `-1`, `ULLONG_MAX`, `CXErrorCode`, `CXSaveError`, `CXTypeLayoutError`.

Dependencies:
- Pulls in other public C headers for diagnostics, files, source locations, strings, build/extern/platform macros.
- `CINDEX_LINKAGE` and `LLVM_CLANG_C_EXTERN_C_BEGIN/END` make the declarations cross-platform and C/C++ safe.

Integration role:
- This header is the stable FFI boundary for IDEs, indexers, code intelligence tools, bindings in other languages, and ABI-sensitive binary consumers.
- It ties together many subsystems: source management, diagnostics, AST cursors/types, code completion, module inspection, inline asm inspection, symbol indexing callbacks, tokenization, and misc utility/version queries.

Risks:
- ABI fragility if consumers hardcode enum values or struct layouts incorrectly; `CXIndexOptions.Size` must be initialized exactly as documented.
- Many APIs require strict lifetime discipline: e.g. translation units must outlive cursors/locations/tokens/target info; strings/diagnostics/resource-usage objects need disposal.
- Sentinel-return APIs are easy to misuse if caller skips cursor/type kind validation.
- Deprecations remain in the ABI (`clang_CXIndex_setGlobalOptions`, remapping APIs, old binary operator helpers), so wrappers must distinguish modern vs legacy entry points.
- Header is extensive and mixes multiple conceptual layers; binding generators need careful filtering and ownership modeling.

Study notes:
- Read by subsystem: index/TU lifecycle, cursor/type APIs, traversal, completion, indexing callbacks. Treat it as several APIs in one file.
- Watch recurring patterns: opaque handle + create/dispose; “same as X but returns error code”; bitmask enums; null/invalid sentinels.
- The numeric cursor/type enums are effectively protocol values for tooling interoperability and should be preserved exactly in bindings.

## `sources/llvm-project/clang/include/clang-c/Platform.h`
Purpose: minimal portability layer for the C API’s symbol visibility and deprecation annotations.

Important symbols/configuration:
- `CINDEX_LINKAGE` resolves to `__declspec(dllexport/dllimport)` on Windows/Cygwin when exports are enabled, `__attribute__((visibility("default")))` on GCC-like platforms, or empty otherwise.
- `CINDEX_EXPORTS` is enabled unless `CINDEX_NO_EXPORTS` is set.
- `_CINDEX_LIB_` selects export vs import on Windows builds.
- `CINDEX_DEPRECATED` maps to GCC or MSVC deprecation attributes.

Dependencies:
- Only depends on `clang-c/ExternC.h` for C linkage wrappers.

Integration role:
- Included by public C headers such as `Index.h` and `Rewrite.h`; centralizes ABI/export decoration so declarations stay uniform across the C API surface.

Risks:
- Build-system defines (`CINDEX_NO_EXPORTS`, `_CINDEX_LIB_`) directly affect binary visibility/import semantics; misconfiguration can produce missing exports or wrong import attributes.
- This file is ABI-tooling relevant because every public function declaration depends on these macros.

Study notes:
- Small but foundational: if `libclang` linkage issues appear, this header is one of the first places to inspect.
- The logic is intentionally preprocessor-only; no runtime behavior exists here.

## `sources/llvm-project/clang/include/clang-c/Rewrite.h`
Purpose: small public C API for source rewriting against a `CXTranslationUnit`.

Important symbols/configuration:
- Opaque handle: `CXRewriter`.
- Lifecycle and operations:
  - `clang_CXRewriter_create`
  - `clang_CXRewriter_insertTextBefore`
  - `clang_CXRewriter_replaceText`
  - `clang_CXRewriter_removeText`
  - `clang_CXRewriter_overwriteChangedFiles`
  - `clang_CXRewriter_writeMainFileToStdOut`
  - `clang_CXRewriter_dispose`

Dependencies:
- Depends on `CXString.h`, `ExternC.h`, `Index.h`, `Platform.h`.
- Uses `CXTranslationUnit`, `CXSourceLocation`, and `CXSourceRange` from the main C index API.

Integration role:
- Extends `libclang` beyond read-only analysis into text transformation, likely for tooling/refactoring workflows built on top of translation-unit source coordinates.

Risks:
- API is intentionally thin; no visible conflict-resolution, transaction, or encoding semantics are described here.
- `overwriteChangedFiles` writes to disk directly, so callers must treat it as side-effecting and failure-prone.
- Because edits are location/range-based, correctness depends on valid TU/source mapping and likely on edit ordering rules not described here.

Study notes:
- This is a convenience veneer, not a full refactoring framework.
- For research, pair it conceptually with `Index.h` source-location/range APIs; rewriting depends entirely on those coordinate types.

## `sources/llvm-project/clang/include/clang/APINotes/APINotesManager.h`
Purpose: C++ manager for discovering, loading, caching, and selecting API Notes readers that apply external annotations to declarations.

Important symbols/configuration:
- Class `clang::api_notes::APINotesManager`.
- Key state:
  - `SourceManager &SM`
  - `ImplicitAPINotes`
  - `VersionIndependentSwift`
  - `llvm::VersionTuple SwiftVersion`
  - `CurrentModuleReaders[2]` split by `ReaderKind { Public, Private }`
  - `Readers` cache: maps header directories to either a loaded `APINotesReader*` or redirected directory via `llvm::PointerUnion`.
- Key private helpers:
  - `loadAPINotes(FileEntryRef/StringRef)`
  - `loadAPINotes(const DirectoryEntry*, FileEntryRef)`
  - `findAPINotesFile(...)`
  - `loadFrameworkAPINotes(...)`
- Public workflow:
  - construction from `SourceManager` and `LangOptions`
  - `setSwiftVersion`
  - load current-module notes from filesystem or compiled buffers
  - enumerate current module readers
  - `findAPINotes(SourceLocation)` to locate applicable readers
  - `captureVersionIndependentSwift()`

Dependencies:
- Clang frontend/file system abstractions: `SourceLocation`, `SourceManager`, `Module`, `DirectoryEntry`, `FileEntry`, `LangOptions`.
- LLVM ADTs: `ArrayRef`, `DenseMap`, `PointerUnion`, `StringRef`, `VersionTuple`.
- Depends on `APINotesReader`.

Integration role:
- Bridge between frontend source locations/modules and the lower-level binary/source API notes readers.
- Handles module-scoped public/private note separation and directory-based lookup/caching.

Risks:
- Raw pointer storage for readers (`CurrentModuleReaders`, cached `APINotesReader*`) means ownership is non-obvious in the interface; implementation discipline matters.
- Public/private invariant is asserted: private reader requires public reader.
- Search/load behavior depends on framework vs library path conventions; path resolution bugs would silently change annotation coverage.
- Swift-version and “version-independent” behavior affect semantic application of notes, so configuration mismatches can alter exposed attributes without source changes.

Study notes:
- This header shows policy and caching, not annotation schema. Read it together with `APINotesReader.h` and `APINotesOptions.h`.
- `findAPINotes(SourceLocation)` appears to be the operational entry point from semantic analysis.

## `sources/llvm-project/clang/include/clang/APINotes/APINotesOptions.h`
Purpose: simple option container describing how API Notes lookup/filtering should behave.

Important symbols/configuration:
- Class `clang::APINotesOptions`.
- Fields:
  - `llvm::VersionTuple SwiftVersion`
  - `std::vector<std::string> ModuleSearchPaths`

Dependencies:
- `llvm/Support/VersionTuple.h`, STL string/vector.

Integration role:
- Configuration object for consumers that need to choose Swift-version filtering and module-specific search roots for `.apinotes` files.

Risks:
- Very little validation is visible here; malformed search paths or inconsistent version configuration must be handled elsewhere.
- The comment specifies a naming/layout convention (`<ModuleName>.apinotes`) that downstream code relies on.

Study notes:
- This file is pure configuration state, useful for identifying external knobs without exposing behavior.
- Small but important when tracing how API notes enter a build/module pipeline.

## `sources/llvm-project/clang/include/clang/APINotes/APINotesReader.h`
Purpose: binary API Notes reader interface for querying externally stored annotations keyed by Objective-C/C/C++ entities and filtered by Swift version.

Important symbols/configuration:
- Class `clang::api_notes::APINotesReader` with pimpl `Implementation`.
- Factory: `Create(std::unique_ptr<llvm::MemoryBuffer>, llvm::VersionTuple) -> Expected<unique_ptr<APINotesReader>>`.
- Copy disabled; lifetime managed by `unique_ptr`.
- Nested template `VersionedInfo<T>` encapsulates all versioned results plus a selected entry for the desired Swift version. It exposes iteration, indexing, size, and selected-index inspection.
- Query surface covers:
  - Objective-C classes/protocols/properties/methods
  - fields
  - C++ methods
  - global variables/functions
  - enum constants
  - tags / typedefs / namespaces
  - lookup of context IDs for classes/protocols/tags/namespaces

Dependencies:
- `clang/APINotes/Types.h` for domain types like `ContextID`, `ContextInfo`, `ObjCMethodInfo`, etc.
- LLVM support: `Error`, `Expected`, `MemoryBuffer`, `VersionTuple`.
- Uses `std::optional` and `llvm::SmallVector`.

Integration role:
- Query engine behind `APINotesManager`; consumers ask semantic questions by name/context and receive version-aware metadata.
- Serves compiled API-notes binary format, separating storage/serialization from semantic application.

Risks:
- Name/context-based lookup means callers must provide the correct contextual identity; wrong context can yield silent misses.
- `VersionedInfo` can contain multiple applicable records plus a selected one, so callers must understand whether to use only `Selected` or inspect all versions.
- Constructor is private and error-producing, forcing factory creation; bindings or tests must respect the `Expected` path.

Study notes:
- `Types.h` is the missing schema backbone; this header reveals query shape but not payload contents.
- The API is read-only and intentionally fine-grained, suggesting the binary format is indexed for targeted lookup rather than full traversal.

## `sources/llvm-project/clang/include/clang/APINotes/APINotesWriter.h`
Purpose: binary API Notes writer interface that serializes externally authored annotation data into the format consumed by `APINotesReader`.

Important symbols/configuration:
- Class `clang::api_notes::APINotesWriter` with pimpl `Implementation`.
- Constructor takes `ModuleName` and optional source `FileEntry*`.
- Output method: `writeToStream(raw_ostream&)`.
- Mutating population APIs mirror reader query categories:
  - `addContext`
  - `addObjCProperty`, `addObjCMethod`
  - `addCXXMethod`, `addField`
  - `addGlobalVariable`, `addGlobalFunction`
  - `addEnumConstant`, `addTag`, `addTypedef`
- Every add method includes `llvm::VersionTuple SwiftVersion`, making versioned serialization first-class.

Dependencies:
- `clang/APINotes/Types.h`
- LLVM `StringRef`, `VersionTuple`, `raw_ostream`
- forward declaration of `clang::FileEntry`

Integration role:
- Producer side of the API Notes binary format; likely used by the YAML compiler or other build-time tooling to emit note files consumed later by Clang semantic passes.

Risks:
- Correctness depends on consistent context ID threading from `addContext` into later additions.
- Writer API exposes no validation/result codes here; error handling likely occurs in implementation or downstream stream usage.
- Versioning is explicit on every insertion, so omitted/misassigned version tuples can materially change later reader selection.

Study notes:
- Read side and write side are intentionally symmetric at the entity-category level.
- Because output is streamed, this likely supports deterministic compilation of notes artifacts in tooling pipelines.

## `sources/llvm-project/clang/include/clang/APINotes/APINotesYAMLCompiler.h`
Purpose: YAML-facing utility API for testing and compiling API Notes text format into the binary form.

Important symbols/configuration:
- `parseAndDumpAPINotes(StringRef, raw_ostream&)`: parse YAML and emit a normalized/debug dump.
- `compileAPINotes(StringRef YAMLInput, const FileEntry *SourceFile, raw_ostream &OS, DiagHandlerTy = nullptr, void *DiagHandlerCtxt = nullptr)`: compile YAML to binary with optional diagnostics callback.

Dependencies:
- LLVM `StringRef`, `SourceMgr`, `raw_ostream`.
- Forward declaration of `clang::FileEntry`.

Integration role:
- Tooling/build bridge from human-authored YAML API notes into the binary representation handled by `APINotesWriter`/`APINotesReader`.
- `parseAndDumpAPINotes` explicitly supports format-processing tests.

Risks:
- Diagnostic reporting is callback-based and optional; callers that omit it may lose actionable parse/compile feedback.
- The API surface exposes format conversion only, not filesystem behavior; stream handling and source-file association matter externally.

Study notes:
- This is the textual ingestion edge of the APINotes subsystem.
- Good entry point for understanding authoring flow: YAML input -> compiler -> binary notes -> reader/manager during compilation.

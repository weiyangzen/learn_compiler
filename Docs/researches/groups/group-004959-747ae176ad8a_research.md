## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/JSONFormatImpl.cpp`
- Purpose: core JSON serialization/deserialization implementation for SSAF model objects, summaries, encodings, and WPA results; also registers the `"json"` `SerializationFormat` and the JSON-specific registries.
- Important symbols/config: `SSAFJSONFormatAnchorSource`, `LLVM_DEFINE_REGISTRY` for `JSONFormat::FormatInfo` and `AnalysisResultRegistry::Codec`, `RegisterJSONFormat("json", ...)`, `readJSON`, `writeJSON`, and the large family of `*FromJSON`/`*ToJSON` helpers. File schema uses keys like `"kind"`, `"name"`, `"usr"`, `"suffix"`, `"namespace"`, `"id_table"`, `"linkage_table"`, `"summary_name"`, `"summary_data"`, and entity IDs as `{"@": <u64>}`.
- Dependencies: LLVM JSON, filesystem, memory buffer, registry, `ErrorBuilder`, model string-conversion helpers, summary/entity abstractions, and registry-driven `FormatInfo`/analysis-result codecs.
- Integration role: this is the normalization layer between persistent JSON and in-memory SSAF types. Higher-level readers/writers in `TUSummary.cpp`, `LUSummary.cpp`, `WPASuite.cpp`, and encoding files delegate almost all field-level parsing here.
- Risks: heavy reliance on exact JSON schema and exact registered summary/analysis names; duplicate map insertions are rejected; `entitySummaryToJSON`/`entityDataMapEntryToJSON` use fatal paths for impossible internal mismatches; `encodingDataMapEntryToJSON` uses unchecked `static_cast` to `JSONEntitySummaryEncoding`; write path refuses overwrites and only lightly validates parent directory existence.
- Study notes: the file is structured by data type and reuses small shared helpers (`entityNameCoreFromJSON`, `entityIdTableFromJSONImpl`, `entityIdTableEntryIdFromJSON`) to keep TU/LU handling symmetric. Linkage-table parsing is stricter than simple map loading because it verifies exact correspondence with `IdTable`.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/JSONFormatImpl.h`
- Purpose: internal header shared by the JSONFormat implementation TUs; declares aliases, constants, error-message strings, and free helper APIs, not public API.
- Important symbols/config: `Array/Object/Value` aliases, `JSONFormatFileExtension = ".json"`, `JSONEntityIdKey = "@"`, and `ErrorMessages::*` literals used to build layered diagnostics.
- Dependencies: public `JSONFormat.h`, `JSONEntitySummaryEncoding.h`, `EntitySummaryEncoding`, model headers, `ErrorBuilder`, LLVM JSON/filesystem/path/registry support.
- Integration role: provides the common vocabulary and error text that keeps all JSON readers/writers consistent across TU/LU/WPA/encoding files.
- Risks: error strings and JSON constants are effectively ABI for tests and diagnostics; changing them would affect all serializer callers and plugin implementations using JSON callbacks.
- Study notes: comments explicitly frame this as subdirectory-private infrastructure; most higher-level `.cpp` files include only this header plus the concrete summary type they materialize.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/LUSummary.cpp`
- Purpose: reads and writes full `LUSummary` JSON files.
- Important symbols/config: `readLUSummary`, `writeLUSummary`; root JSON fields are `"lu_namespace"`, `"id_table"`, `"linkage_table"`, and `"data"`.
- Dependencies: `JSONFormatImpl.h`, `LUSummary.h`, and `std::set` for exact linkage-table ID verification.
- Integration role: orchestration layer over lower-level JSON helpers. It constructs `LUSummary`, fills namespace/id/linkage/data in sequence, and wraps errors with both field and file context.
- Risks: deserialization is all-or-nothing and schema-strict; linkage table must match `IdTable` exactly, so stale or partially generated JSON is rejected; write path depends on `summaryDataMapToJSON`, which can fail on missing/unregistered summary codecs.
- Study notes: read order matters because `summaryDataMapFromJSON` needs the already-populated `IdTable`, and linkage validation derives `ExpectedIds` from that same table.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/LUSummaryEncoding.cpp`
- Purpose: JSON reader/writer for `LUSummaryEncoding`, preserving encoded summary payloads instead of decoding them into typed `EntitySummary` instances.
- Important symbols/config: `readLUSummaryEncoding`, `writeLUSummaryEncoding`; root schema mirrors `LUSummary` with `"lu_namespace"`, `"id_table"`, `"linkage_table"`, `"data"`.
- Dependencies: `JSONFormatImpl.h`, `LUSummaryEncoding.h`, `std::set`.
- Integration role: enables a “raw encoded summary” path, likely for entity-linking or deferred decoding workflows, while reusing the same namespace/id/linkage schema as concrete summaries.
- Risks: error contexts incorrectly label everything as `"LUSummary"` rather than `"LUSummaryEncoding"`, which may blur diagnostics; encoded payloads are trusted as opaque JSON objects and not semantically validated here.
- Study notes: structurally almost identical to `LUSummary.cpp`; the key behavioral difference is `encodingSummaryDataMapFromJSON`/`ToJSON` instead of typed `summaryDataMap*`.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/TUSummary.cpp`
- Purpose: JSON reader/writer for `TUSummary` files.
- Important symbols/config: `readTUSummary`, `writeTUSummary`; root fields are `"tu_namespace"`, `"id_table"`, `"linkage_table"`, and `"data"`. TU namespace is a single `BuildNamespace` object, not an array.
- Dependencies: `JSONFormatImpl.h`, `TUSummary.h`, `std::set`.
- Integration role: TU analogue of `LUSummary.cpp`, bridging persistent TU summary files to in-memory `TUSummary`.
- Risks: same schema strictness and exact linkage/id-table consistency checks as LU summaries; write path fails if any summary type lacks registered JSON `FormatInfo`.
- Study notes: TU/LU differences are mostly namespace shape and entity-name encoding, while the rest of the pipeline is intentionally parallel.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/TUSummaryEncoding.cpp`
- Purpose: JSON reader/writer for `TUSummaryEncoding`, keeping summary bodies in encoded form.
- Important symbols/config: `readTUSummaryEncoding`, `writeTUSummaryEncoding`; schema mirrors `TUSummary` with `"tu_namespace"`, `"id_table"`, `"linkage_table"`, `"data"`.
- Dependencies: `JSONFormatImpl.h`, `TUSummaryEncoding.h`, `std::set`.
- Integration role: encoded-form variant of TU summary serialization, useful when later stages want raw JSON-preserved summary bodies.
- Risks: diagnostics are labeled `"TUSummary"` rather than `"TUSummaryEncoding"`; encoded summary objects are shape-checked only at the outer entry level.
- Study notes: close parallel with `LUSummaryEncoding.cpp`; the duplication suggests the framework treats TU/LU schemas as separate top-level artifacts even when encoded.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/WPASuite.cpp`
- Purpose: JSON reader/writer for `WPASuite`, including per-analysis result codec dispatch.
- Important symbols/config: `analysisResultMapEntryFromJSON`, `analysisResultMapEntryToJSON`, `analysisResultMapFromJSON`, `analysisResultMapToJSON`, `readWPASuite`, `writeWPASuite`; root fields are `"id_table"` and `"results"`, and each result entry uses `"analysis_name"` plus `"result"`.
- Dependencies: `JSONFormatImpl.h`, `WPASuite.h`, `AnalysisResultRegistry` via `JSONFormat::AnalysisResultRegistry::instantiate`.
- Integration role: serialization boundary for whole-program analysis outputs; each plugin/core analysis can provide its own JSON codec while the suite format remains generic.
- Risks: successful deserialization depends on matching runtime registration of analysis result codecs; duplicate analysis names are rejected; `WPASuite` uses LU-style entity IDs (`luEntityIdTableFromJSON`), so consumers must agree on linked-entity identity semantics.
- Study notes: unlike summary serialization, result serialization does not use `ErrorBuilder` uniformly inside codec implementations; plugin codecs can surface raw LLVM errors directly.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/SerializationFormatRegistry.cpp`
- Purpose: defines the global registry for serialization formats and provides simple lookup/printing helpers.
- Important symbols/config: `LLVM_DEFINE_REGISTRY(SerializationFormatRegistry)`, `isFormatRegistered`, `makeFormat`, `printAvailableFormats`.
- Dependencies: `SerializationFormatRegistry.h`, LLVM registry machinery, `std::unique_ptr`.
- Integration role: central plugin-style factory used by frontends and CLI utilities to map format names/extensions to concrete `SerializationFormat` instances such as JSON.
- Risks: `makeFormat` asserts on unknown names instead of returning an error, so callers must validate via `isFormatRegistered` first.
- Study notes: registry iteration is linear; acceptable because number of formats is expected to be very small.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/SummaryData/LUSummaryConsumer.cpp`
- Purpose: converts raw `LUSummary` per-summary `EntitySummary` maps into `SummaryData` objects using registered builders, consuming entries from the LU summary as it goes.
- Important symbols/config: `build(LUDataIterator)`, `build(const SummaryName &)`, `run(ArrayRef<SummaryName>)`, `run() &&`.
- Dependencies: `LUSummaryConsumer.h`, `SummaryDataBuilderRegistry`, `ErrorBuilder`.
- Integration role: post-deserialization transformation layer from generic summary storage to analysis-specific aggregated `SummaryData` instances.
- Risks: destructive behavior is intentional: `build` moves summaries into the builder and erases the source map entry; `run() &&` suppresses errors with `llvm::consumeError`, so failures silently skip analyses in the bulk-consume path.
- Study notes: iterator-advance comment is important; it relies on `std::map` erase invalidating only the erased iterator.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/SummaryData/SummaryDataBuilderRegistry.cpp`
- Purpose: registry implementation for `SummaryDataBuilderBase`.
- Important symbols/config: `using RegistryT = llvm::Registry<SummaryDataBuilderBase>`, `LLVM_DEFINE_REGISTRY(RegistryT)`, `contains`, `instantiate`, internal `findEntry`.
- Dependencies: `SummaryDataBuilderRegistry.h`, LLVM registry.
- Integration role: runtime factory that lets `LUSummaryConsumer` turn summary names into builder implementations.
- Risks: `instantiate` returns `nullptr` on miss rather than an error object, so callers must translate absence themselves.
- Study notes: unlike `AnalysisRegistry`, lookup key is raw `StringRef` rather than strong `SummaryName`.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Support/ErrorBuilder.cpp`
- Purpose: implements layered LLVM error construction with context stacking and wrapped-error flattening.
- Important symbols/config: `ErrorSeparator = " + "`, `ContextSeparator = "\n"`, `ErrorBuilder::wrap`, `context`, `build`.
- Dependencies: `ErrorBuilder.h`, LLVM error/string helpers, `assert`.
- Integration role: common error-reporting substrate used throughout JSON, registry, and analysis driver code to convert low-level errors into readable multi-line diagnostics.
- Risks: `wrap` collapses all nested errors into one combined string, losing typed error structure; first error code wins; assertions guard misuse in debug builds only.
- Study notes: `build()` reverses the stored context stack so the highest-level operation appears first, which explains the frequent chained `.context(...)` style in callers.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/TUSummary/ExtractorRegistry.cpp`
- Purpose: registry implementation for TU summary extractors.
- Important symbols/config: `LLVM_DEFINE_REGISTRY(clang::ssaf::TUSummaryExtractorRegistry)`, `isTUSummaryExtractorRegistered`, `makeTUSummaryExtractor`, `printAvailableTUSummaryExtractors`.
- Dependencies: `ExtractorRegistry.h`, `TUSummaryExtractor.h`, LLVM registry.
- Integration role: enables frontend-driven selection of extractor AST consumers by summary name.
- Risks: `makeTUSummaryExtractor` asserts on unknown names, so validation must happen beforehand; registry iteration is linear.
- Study notes: mirrors `SerializationFormatRegistry.cpp` closely, reinforcing the framework’s registry-heavy extension model.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/TUSummary/TUSummaryBuilder.cpp`
- Purpose: low-level mutation helpers for building `TUSummary`.
- Important symbols/config: `addEntity`, `addSummaryImpl`.
- Dependencies: `TUSummaryBuilder.h`, entity/model headers, `TUSummary.h`.
- Integration role: shared builder used by extractors to create stable entity IDs, linkage entries, and per-summary storage.
- Risks: `addEntity` asserts that any previously recorded linkage for an entity matches the new one; inconsistent extractor behavior becomes a hard debug failure. Duplicate summary insertion is not rejected here beyond `try_emplace`’s boolean return.
- Study notes: entity identity is canonicalized through `Summary.IdTable.getId(EN)` before linkage/data insertion, so later analyses can rely on shared IDs.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/TUSummary/TUSummaryExtractor.cpp`
- Purpose: helper implementation for extractor subclasses, especially mapping Clang declarations to SSAF entity IDs.
- Important symbols/config: `getLinkageForDecl`, `TUSummaryExtractor::addEntity`, `addEntityForReturn`.
- Dependencies: Clang AST declarations/linkage, `ASTEntityMapping`, entity/linkage model, `TUSummaryBuilder`.
- Integration role: bridges Clang AST linkage semantics to SSAF’s coarser `EntityLinkageType` and centralizes entity-name lookup before insertion into the TU summary.
- Risks: multiple Clang linkage kinds collapse to `Internal`; if finer distinctions matter later, they are lost here. `llvm_unreachable` guards assume exhaustive handling of Clang linkage enums.
- Study notes: return-value entities are treated specially through `getEntityNameForReturn`, implying SSAF models function returns as separately nameable entities.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisDriver.cpp`
- Purpose: orchestrates analysis execution over an `LUSummary`, including dependency sorting, summary-analysis execution, derived-analysis execution, and WPASuite assembly.
- Important symbols/config: constructor taking `std::unique_ptr<LUSummary>`, `toposort`, `executeSummaryAnalysis`, `executeDerivedAnalysis`, `execute`, `run() &&`, `run(ArrayRef<AnalysisName>)`.
- Dependencies: `ErrorBuilder`, `AnalysisRegistry`, `DerivedAnalysis`, `SummaryAnalysis`, LLVM algorithms/errors.
- Integration role: runtime engine for whole-program analyses. It instantiates registered analyses, resolves dependencies via DFS topological sort, feeds summary data or prior results into each analysis, then stores outputs in `WPASuite`.
- Risks: dependency cycles surface as runtime errors; missing summary data for a summary analysis aborts execution; `executeDerivedAnalysis` treats unsorted dependencies as a fatal internal invariant breach; `run() &&` moves out `LU->IdTable` while the const overload copies it.
- Study notes: `toposort` stores instantiated analyses in postorder, so execution order is the dependency order. The `AnalysisBase::Kind` switch is the main dispatch seam between summary-backed and derived analyses.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisName.cpp`
- Purpose: stream-printing support for `AnalysisName`.
- Important symbols/config: `operator<<(llvm::raw_ostream &, const AnalysisName &)`.
- Dependencies: `AnalysisName.h`.
- Integration role: improves diagnostics and formatting wherever `AnalysisName` is streamed.
- Risks: none apparent; behavior is simple and stable.
- Study notes: output format is `AnalysisName(<raw-name>)`, which is what error paths using `{0}` on `AnalysisName` likely surface.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisRegistry.cpp`
- Purpose: registry implementation for whole-program analyses.
- Important symbols/config: `SSAFAnalysisRegistryAnchorSource`, `LLVM_DEFINE_REGISTRY(RegistryT)`, static `getAnalysisNames`, `contains`, `names`, `instantiate`.
- Dependencies: `AnalysisRegistry.h`, `ErrorBuilder`, LLVM registry/algorithms.
- Integration role: central discovery/factory mechanism used by `AnalysisDriver` and plugin analyses.
- Risks: two sources of truth exist: the LLVM registry entries and the separate static `std::vector<AnalysisName>` returned by `names()`. The visible code only shows lookup against registry entries; correctness depends on registration code also populating `getAnalysisNames()`.
- Study notes: unlike other registries, unknown analysis instantiation returns a proper `llvm::Error` rather than asserting.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Frontend/CMakeLists.txt`
- Purpose: builds the SSAF frontend support library.
- Important symbols/config: `add_clang_library(clangScalableStaticAnalysisFrameworkFrontend ...)`, source `TUSummaryExtractorFrontendAction.cpp`, link deps on `clangAST`, `clangBasic`, `clangFrontend`, `clangScalableStaticAnalysisFrameworkAnalyses`, `clangScalableStaticAnalysisFrameworkCore`, `clangSema`, and LLVM `Support`.
- Dependencies: CMake/LLVM build system and the listed Clang/SSAF libraries.
- Integration role: packages the frontend action that injects TU summary extraction into Clang compilation flows.
- Risks: frontend library directly depends on both core and analyses libraries, so extractor-side registration likely depends on those link relationships being preserved.
- Study notes: only one source file is listed, suggesting this library is intentionally thin.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Frontend/TUSummaryExtractorFrontendAction.cpp`
- Purpose: wraps a normal frontend action with TU summary extraction and serialization.
- Important symbols/config: `parseOutputFileFormatAndPathOrReportError`, `reportUnrecognizedExtractorNames`, `makeTUSummaryExtractors`, internal `TUSummaryRunner`, `TUSummaryExtractorFrontendAction::CreateASTConsumer`. Uses frontend options `SSAFTUSummaryFile` and `SSAFExtractSummaries`.
- Dependencies: Clang frontend/diagnostics/AST consumer APIs, `SerializationFormatRegistry`, `ExtractorRegistry`, `TUSummaryBuilder`, `TUSummary`, LLVM path/string utilities, I/O sandbox support.
- Integration role: command-line entrypoint glue. It validates requested format/extractors, multiplexes AST consumers so extraction runs alongside the wrapped action, keeps AST alive for both, and writes the summary after parsing.
- Risks: output format detection is extension-based and strips the extension before validation but still writes to the original path; comment/implementation imply the registry key is the extension text without the leading dot. Sandboxing is explicitly disabled during write via `scopedDisable()`. Failure to write only emits a warning diagnostic.
- Study notes: the constructor sequencing of `TUSummaryRunner` is deliberate because extractors need a `TUSummaryBuilder` referencing a fully alive `TUSummary`; `MultiplexConsumer::Consumers` is assigned after base construction.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Plugins/CMakeLists.txt`
- Purpose: top-level build gate for SSAF plugins.
- Important symbols/config: plugin subtree only enabled when `CLANG_PLUGIN_SUPPORT`, `LLVM_ENABLE_PLUGINS`, and `NOT WIN32`; currently adds `ExamplePlugin`.
- Dependencies: CMake plugin support and non-Windows dynamic loading model.
- Integration role: enforces that plugins are built as dynamically loaded modules sharing the host tool’s LLVM/Clang/SSAF state instead of statically linking duplicate copies.
- Risks: Windows/PE-COFF is intentionally unsupported because unresolved-symbol module loading is required; comments indicate duplicate `llvm::Registry` state is a real failure mode if link strategy is wrong.
- Study notes: the comments are important architecture guidance, not just build trivia; plugin correctness depends on this dynamic-link discipline.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Plugins/ExamplePlugin/AnalysisResults.h`
- Purpose: defines example plugin analysis result payload types shared across plugin analyses/codecs.
- Important symbols/config: `TagsAnalysisResult` with `std::vector<std::string> Tags`, `PairsAnalysisResult` with `std::vector<std::pair<EntityId, int>> PairCounts`, each with static `analysisName()`.
- Dependencies: SSAF `EntityId`, `AnalysisName`, `AnalysisResult`, STL containers.
- Integration role: shared type declarations used by example summary and derived analyses plus JSON result codec registrations.
- Risks: analysis names are stringly typed and must exactly match registry/codec expectations.
- Study notes: result types are plain data carriers; serialization logic lives in the `.cpp` analysis files rather than here.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Plugins/ExamplePlugin/CMakeLists.txt`
- Purpose: builds the example plugin module.
- Important symbols/config: `add_llvm_library(SSAFExamplePlugin MODULE BUILDTREE_ONLY ...)`, sources `TagsAnalysis.cpp`, `PairsAnalysis.cpp`, `TagsPairsAnalysis.cpp`, `PLUGIN_TOOL clang-ssaf-format`, and include-path-only dependency on `clangScalableStaticAnalysisFrameworkCore`.
- Dependencies: LLVM/Clang plugin build machinery and the host tool’s exported symbols.
- Integration role: demonstrates the intended plugin packaging model for out-of-tree or optional SSAF analyses.
- Risks: intentionally no static link deps; plugin loadability depends on host tool already providing all referenced SSAF/LLVM symbols.
- Study notes: comments reinforce the same “never statically link LLVM into plugins” rule as the parent `CMakeLists.txt`.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Plugins/ExamplePlugin/PairsAnalysis.cpp`
- Purpose: example end-to-end plugin component defining a summary type, its JSON summary codec, an analysis result codec, and a summary analysis that counts per-entity pair entries.
- Important symbols/config: `PairsEntitySummary`, `serializePairsEntitySummary`, `deserializePairsEntitySummary`, `PairsEntitySummaryFormatInfo` registration, `serializePairsAnalysisResult`, `deserializePairsAnalysisResult`, `RegisterPairsResultForJSON`, and `PairsAnalysis : SummaryAnalysis<PairsAnalysisResult, PairsEntitySummary>`.
- Dependencies: SSAF JSON format APIs, `EntitySummary`, `AnalysisRegistry`, `SummaryAnalysis`, LLVM JSON/registry/error support, shared `AnalysisResults.h`.
- Integration role: concrete example of how plugins extend both the summary serialization registry and the analysis execution registry.
- Risks: deserializer error handling mixes raw `createStringError` with nested `toString(Expected*.takeError())`, flattening inner structure; integer counts are narrowed to `int`; no deduplication or semantic validation of pair contents.
- Study notes: entity IDs in plugin-defined JSON summaries are encoded using the framework callback, so plugins do not hardcode the `{"@" : ...}` schema themselves.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Plugins/ExamplePlugin/TagsAnalysis.cpp`
- Purpose: example plugin summary analysis collecting unique tags across all entities, plus matching JSON codecs for summary data and result data.
- Important symbols/config: `TagsEntitySummary`, `serializeTagsEntitySummary`, `deserializeTagsEntitySummary`, `TagsEntitySummaryFormatInfo` registration, `serializeTagsAnalysisResult`, `deserializeTagsAnalysisResult`, `RegisterTagsResultForJSON`, and `TagsAnalysis`.
- Dependencies: same core JSON/analysis infrastructure as `PairsAnalysis.cpp`, plus `<algorithm>` for sort/unique.
- Integration role: second exemplar showing a simple string-list summary type and a summary analysis whose `finalize()` canonicalizes aggregate output.
- Risks: tag ordering in input summaries is ignored in final result because output is sorted/deduplicated; string errors are ad hoc and not layered through `ErrorBuilder`.
- Study notes: good reference for plugin authors needing a minimal summary codec that does not involve cross-entity references.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Plugins/ExamplePlugin/TagsPairsAnalysis.cpp`
- Purpose: example derived analysis consuming `TagsAnalysisResult` and `PairsAnalysisResult` to compute aggregate counts/statistics, with its own result JSON codec.
- Important symbols/config: `TagsPairsAnalysisResult`, `serializeTagsPairsAnalysisResult`, `deserializeTagsPairsAnalysisResult`, `RegisterSummaryResultForJSON`, and `TagsPairsAnalysis : DerivedAnalysis<...>`.
- Dependencies: SSAF JSON format and analysis registry, `DerivedAnalysis`, LLVM JSON/error/registry support, shared plugin result types.
- Integration role: illustrates the dependency-driven WPA layer: this analysis depends on two prior analyses and converges immediately in `initialize()`.
- Risks: result fields are `int`, so very large datasets could overflow; `step()` hardcodes immediate convergence, so any future iterative logic would require contract changes.
- Study notes: useful reference for the `DerivedAnalysis` API shape: dependency injection happens via typed `initialize(...)`, and `step()` returns `false` when already complete.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Tool/CMakeLists.txt`
- Purpose: builds the shared SSAF tool support library.
- Important symbols/config: `add_clang_library(clangScalableStaticAnalysisFrameworkTool Utils.cpp ...)`, link deps on `clangBasic`, `clangScalableStaticAnalysisFrameworkCore`, and LLVM `Support`.
- Dependencies: CMake, core SSAF library, Clang basic support.
- Integration role: packages reusable CLI utilities for SSAF tools, especially format/path/plugin handling.
- Risks: only `Utils.cpp` is present here, so tool-wide behavior is concentrated in that file.
- Study notes: library is separate from frontend/core, indicating intended reuse across multiple command-line tools.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Tool/Utils.cpp`
- Purpose: shared CLI/runtime utilities for SSAF tools: version setup, fatal reporting, plugin loading, and input/output format-file validation.
- Important symbols/config: internal `ErrorMessages`, process-global `ToolName`/`ToolVersion`, `printVersion`, MRU-ish cached `getFormatForExtension`, `fromPath`, public `getToolName`, `fail(...)`, `loadPlugins`, `initTool`, `FormatFile::fromInputPath`, `FormatFile::fromOutputPath`.
- Dependencies: LLVM command-line, dynamic library, filesystem, path, process, color, registry-backed serialization format APIs.
- Integration role: common operational layer for SSAF executables, especially extension-to-format resolution and plugin loading before registry use.
- Risks: extension lookup strips the leading dot and assumes registry names match extensions; cache is explicitly not thread-safe; `fail` exits the process immediately, so these utilities are CLI-oriented, not library-safe; output path validation checks parent-dir writability before format-level write.
- Study notes: comments make clear that registered formats are expected to be very few, so caching is simple and linear. Plugin loading uses `LoadLibraryPermanently`, meaning registrations are expected to happen via static initialization side effects.

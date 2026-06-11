## `sources/llvm-project/clang/include/clang/Parse/RAIIObjectsForParser.h`
- Purpose: parser-scoped RAII helpers that save/restore parser and sema state during recursive parsing, especially delayed diagnostics, delimiter balancing, and special parsing modes.
- Important symbols: `SuppressAccessChecks`, `ParsingDeclRAIIObject`, `ParsingDeclSpec`, `ParsingDeclarator`, `BalancedDelimiterTracker`, and many small state guards like `ExtensionRAIIObject`, `ColonProtectionRAIIObject`, `ParenBraceBracketBalancer`.
- Dependencies/integration/risk: tightly coupled to `Parser` internals (`ParenCount`, `OpenMPDirectiveParsing`, `GreaterThanIsOperator`, identifier poison state) and `Sema::Push/PopParsingDeclaration`; misuse can silently leak/restack diagnostics or restore parser flags incorrectly, so lifecycle ordering is the main study point.

## `sources/llvm-project/clang/include/clang/Rewrite/Core/HTMLRewrite.h`
- Purpose: API for rewriting source into HTML with escaping, highlighting, line numbers, and macro/syntax annotations.
- Important symbols: `instantiateRelexRewriteCache`, `HighlightRange` overloads, `EscapeText` overloads, `AddLineNumbers`, `AddHeaderFooterInternalBuiltinCSS`, `SyntaxHighlight`, `HighlightMacros`.
- Dependencies/integration/risk: depends on `Rewriter`, `Preprocessor`, `SourceLocation`, `llvm::RewriteBuffer`; cache reuse avoids re-lexing repeated files, but cache correctness depends on `FileID`/source-location stability across the TU.

## `sources/llvm-project/clang/include/clang/Rewrite/Core/Rewriter.h`
- Purpose: main high-level text rewrite facade over per-file `llvm::RewriteBuffer`s.
- Important symbols: `RewriteOptions`, `InsertText*`, `RemoveText`, `ReplaceText`, `IncreaseIndentation`, `getEditBuffer`, `overwriteChangedFiles`; `isRewritable` gates edits to raw file locations.
- Dependencies/integration/risk: built around `SourceManager`, `LangOptions`, and `FileID`; comments explicitly note `RemoveLineIfEmpty` can corrupt buffers due to indexing bugs and is inefficient, so callers should prefer explicit range management.

## `sources/llvm-project/clang/include/clang/Rewrite/Core/TokenRewriter.h`
- Purpose: token-granular rewrite utility that tracks raw tokens for one file rather than arbitrary character edits.
- Important symbols: `TokenList`, `TokenAtLoc`, `ScratchBuf`, `AddTokenBefore`, `AddTokenAfter`, private `AddToken`/`RemapIterator`.
- Dependencies/integration/risk: depends on lexed `Token`s, `SourceManager`, `LangOptions`, and scratch storage for synthesized tokens; list/map dual bookkeeping means token-location uniqueness and iterator remapping are the main invariants.

## `sources/llvm-project/clang/include/clang/Rewrite/Frontend/ASTConsumers.h`
- Purpose: declarations for frontend AST consumers that perform rewriting-style outputs.
- Important symbols: `CreateObjCRewriter`, `CreateModernObjCRewriter`, `CreateHTMLPrinter`.
- Dependencies/integration/risk: ties rewriting consumers to `DiagnosticsEngine`, `LangOptions`, `Preprocessor`, and optional output streams; the ObjC rewriter APIs are explicitly runtime-specific/experimental.

## `sources/llvm-project/clang/include/clang/Rewrite/Frontend/FixItRewriter.h`
- Purpose: diagnostic consumer adapter that applies fix-it hints into rewritten files while forwarding diagnostics.
- Important symbols: `FixItOptions` policy knobs (`InPlace`, `FixWhatYouCan`, `FixOnlyWarnings`, `Silent`) and `FixItRewriter` methods `HandleDiagnostic`, `WriteFixedFile(s)`, `Diag`, `IsModified`.
- Dependencies/integration/risk: combines `DiagnosticsEngine`, `edit::EditedSource`, and `Rewriter`; behavior depends on diagnostics stream ordering and fix-it applicability, with `NumFailures`/`PrevDiagSilenced` tracking partial-failure and filtering state.

## `sources/llvm-project/clang/include/clang/Rewrite/Frontend/FrontendActions.h`
- Purpose: frontend action declarations that expose rewrite features as compiler actions.
- Important symbols: `HTMLPrintAction`, `FixItAction`, `FixItRecompile`, `RewriteObjCAction`, `RewriteMacrosAction`, `RewriteTestAction`, `RewriteIncludesAction`.
- Dependencies/integration/risk: integrates with `CompilerInstance`/`FrontendAction` lifecycle; `FixItAction` owns `FixItRewriter`/options across `BeginSourceFileAction` and `EndSourceFileAction`, and `FixItRecompile` wraps another action using rewritten temporary files.

## `sources/llvm-project/clang/include/clang/Rewrite/Frontend/Rewriters.h`
- Purpose: simple declarations for concrete preprocessor-driven rewrite entry points.
- Important symbols: `RewriteMacrosInInput`, `DoRewriteTest`, `RewriteIncludesInInput`.
- Dependencies/integration/risk: driven by `Preprocessor` and `PreprocessorOutputOptions`; thin public surface, with most semantics pushed into implementations.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Analyses/CallGraph/CallGraphSummary.h`
- Purpose: SSAF per-entity summary capturing direct/virtual call edges for one function definition.
- Important symbols: `CallGraphSummary`, nested `Location`, fields `Definition`, `DirectCallees`, `VirtualCallees`, `PrettyName`, static summary name `"CallGraph"`.
- Dependencies/integration/risk: derives from `EntitySummary` and uses `EntityId`; header documents known coverage gaps: no indirect calls, no `ObjCMessageExpr`, no primary template functions.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Analyses/EntityPointerLevel/EntityPointerLevel.h`
- Purpose: models a specific pointer/array indirection level for an SSAF entity and provides translation helpers from AST expressions/declarations.
- Important symbols: `EntityPointerLevel`, transparent `Comparator`, `EntityPointerLevelSet`, `translateEntityPointerLevel`, `createEntityPointerLevel`, `buildEntityPointerLevel`, `incrementPointerLevel`.
- Dependencies/integration/risk: depends on AST `Expr`/`NamedDecl`, `EntityId`, and `TUSummaryExtractor`; correctness hinges on pointer-level numbering semantics and on only constructing valid `(EntityId, level)` pairs.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Analyses/EntityPointerLevel/EntityPointerLevelFormat.h`
- Purpose: JSON serialization/deserialization helpers for pointer-level objects, sets, and maps.
- Important symbols: `entityPointerLevelToJSON/fromJSON`, `entityPointerLevelSetToJSON/fromJSON`, `entityPointerLevelMapToJSON/fromJSON`.
- Dependencies/integration/risk: layered on `JSONFormat` callback hooks for entity-id encoding; flat alternating array encoding for maps is compact but order-sensitive and less self-describing.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Analyses/PointerFlow/PointerFlow.h`
- Purpose: defines SSAF per-entity pointer-flow summary data as source-to-destination edge sets.
- Important symbols: `EdgeSet`, `PointerFlowEntitySummary`, friend accessors/builders, static summary name `"PointerFlow"`.
- Dependencies/integration/risk: uses `EntityPointerLevel` as graph nodes; edge direction is semantic and later inverted from intuitive value flow, so consumers must respect documented propagation meaning.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Analyses/PointerFlow/PointerFlowAnalysis.h`
- Purpose: whole-program result type for aggregated pointer-flow analysis.
- Important symbols: `PointerFlowAnalysisResultName`, `PointerFlowAnalysisResult`, `analysisName()`, `Edges` keyed by `EntityId`.
- Dependencies/integration/risk: bridges per-entity `PointerFlowEntitySummary` data into `AnalysisResult`; comment stresses edge direction is opposite runtime value flow to support property propagation.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Analyses/PointerFlow/PointerFlowFormat.h`
- Purpose: JSON helpers for serializing pointer-flow edge maps.
- Important symbols: `edgeSetToJSON`, `edgeSetFromJSON`.
- Dependencies/integration/risk: encodes each source node with its destination list as nested arrays; decoding must preserve grouping and relies on shared `EntityPointerLevel` JSON codecs.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Analyses/UnsafeBufferUsage/UnsafeBufferUsage.h`
- Purpose: SSAF per-entity summary recording unsafe buffer-related pointer levels.
- Important symbols: `UnsafeBufferUsageEntitySummary`, immutable `UnsafeBuffers`, friend builder/accessor hooks, static summary name `"UnsafeBufferUsage"`.
- Dependencies/integration/risk: built on `EntityPointerLevelSet` and `EntitySummary`; immutability after construction is good for sharing, but all mutation paths are hidden behind friends.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Analyses/UnsafeBufferUsage/UnsafeBufferUsageAnalysis.h`
- Purpose: whole-program result types for initial unsafe-buffer collection and propagated reachability.
- Important symbols: `UnsafeBufferUsageAnalysisResult`, `UnsafeBufferReachableAnalysisResult`, two static analysis-name constants, maps keyed by `EntityId`.
- Dependencies/integration/risk: depends on pointer-flow-compatible `EntityPointerLevelSet` data; the split between seed set and reachable set suggests multi-phase analyses with propagation dependence elsewhere.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/ASTEntityMapping.h`
- Purpose: maps AST declarations to stable SSAF `EntityName`s, including special handling for function returns.
- Important symbols: `getEntityName(const Decl *)`, `getEntityNameForReturn(const FunctionDecl *)`.
- Dependencies/integration/risk: depends on Clang AST declarations and `EntityName`; comments clearly bound supported declaration kinds and exclude implicit/builtin decls, so unsupported cases intentionally return `nullopt`.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/EntityLinker/EntityLinker.h`
- Purpose: links multiple TU summary encodings into one LU summary encoding by deduplicating entities and patching references.
- Important symbols: `EntityLinker`, `link`, `takeOutput`, private `resolveEntity`, `resolve`, `merge`, `patch`, `ProcessedTUNamespaces`.
- Dependencies/integration/risk: operates on serialized `TUSummaryEncoding`/`LUSummaryEncoding` plus linkage/name data; documented fatal behavior for corrupted input makes encoding integrity a hard contract.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/EntityLinker/EntitySummaryEncoding.h`
- Purpose: abstract interface for serialized entity-summary payloads that can patch `EntityId` references without full deserialization.
- Important symbols: `EntitySummaryEncoding::patch`.
- Dependencies/integration/risk: central extension seam for format-specific encodings; every concrete encoding must correctly rewrite all embedded IDs or linking will produce stale cross-entity references.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/EntityLinker/LUSummary.h`
- Purpose: in-memory linked-unit summary containing deduplicated entities, linkage, and decoded entity summaries.
- Important symbols: `LUSummary`, fields `LUNamespace`, `IdTable`, `LinkageTable`, `Data`, public `getNamespace()`.
- Dependencies/integration/risk: friend-heavy ownership model exposes internals to driver/serialization/tests; no public mutation API, so construction is intentionally centralized.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/EntityLinker/LUSummaryEncoding.h`
- Purpose: serialized/formatted counterpart of `LUSummary`.
- Important symbols: `LUSummaryEncoding`, same core fields as `LUSummary` but storing `EntitySummaryEncoding`.
- Dependencies/integration/risk: used as linker output and serializer input; schema must stay structurally parallel to decoded `LUSummary` to keep conversion/simple patching logic aligned.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/EntityLinker/TUSummaryEncoding.h`
- Purpose: serialized translation-unit summary that the linker can merge without reifying concrete summary objects.
- Important symbols: `TUSummaryEncoding`, `TUNamespace`, `IdTable`, `LinkageTable`, `Data`.
- Dependencies/integration/risk: same abstraction pattern as LU encoding but TU-scoped; correctness depends on namespace/linkage tables being complete enough for later resolution.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Model/BuildNamespace.h`
- Purpose: models build-stage namespaces (`CompilationUnit`, `LinkUnit`) and hierarchical qualification across build steps.
- Important symbols: `BuildNamespaceKind`, `BuildNamespace`, `NestedBuildNamespace`, `makeCompilationUnit`, `makeQualified`, comparison and streaming operators.
- Dependencies/integration/risk: value semantics are tuple-based (`Kind`, `Name`, or namespace vector); namespace ordering matters for entity identity, so qualification concatenation is a core study point.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Model/EntityId.h`
- Purpose: lightweight opaque entity handle backed by a table index.
- Important symbols: `EntityId`, private `Index`, ordering/equality operators, stream operator.
- Dependencies/integration/risk: only `EntityIdTable`/serialization friends can construct it; cross-table comparison is mechanically allowed but only semantically valid within the same table.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Model/EntityIdTable.h`
- Purpose: interns `EntityName` values and returns stable `EntityId`s.
- Important symbols: `getId`, `contains`, `forEach`, `count`, backing `std::map<EntityName, EntityId> Entities`.
- Dependencies/integration/risk: never deletes entries, so IDs are append-only; iteration order follows `EntityName` ordering, not insertion order, despite comments calling order unspecified.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Model/EntityLinkage.h`
- Purpose: models linkage visibility for SSAF entities.
- Important symbols: `EntityLinkageType` enum (`None`, `Internal`, `External`), wrapper `EntityLinkage`, comparison and streaming operators.
- Dependencies/integration/risk: wrapper object permits future extension over bare enum use; resolution behavior in linker depends on this being interpreted consistently.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Model/EntityName.h`
- Purpose: globally stable SSAF entity identifier built from a USR, suffix, and build namespace.
- Important symbols: `EntityName`, ctor `(USR, Suffix, Namespace)`, `makeQualified`, tuple-based comparisons.
- Dependencies/integration/risk: identity composition is explicit but opaque to clients; suffix and namespace both participate in ordering/equality, so accidental mismatch in either changes entity identity.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Model/PrivateFieldNames.def`
- Purpose: central X-macro list of private fields exposed to `SerializationFormat` and `TestFixture`.
- Important symbols: `FIELD(CLASS, FIELD_NAME)` entries for model, summary, encoding, and WPA classes.
- Dependencies/integration/risk: used to generate accessor helpers in `SerializationFormat`; list drift is a maintenance hazard because renames/additions require synchronized updates here.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Model/SummaryName.h`
- Purpose: strong typedef for per-entity summary kinds.
- Important symbols: `SummaryName`, string-backed comparisons, `str()`, stream operator.
- Dependencies/integration/risk: distinct from `AnalysisName`; separation prevents mixing whole-program analyses with TU/LU entity-summary routing.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat.h`
- Purpose: concrete `SerializationFormat` implementation for TU/LU/WPA data plus plugin-style summary/result codecs.
- Important symbols: large read/write surface for `TUSummary`, encodings, `LUSummary`, `WPASuite`; callback typedefs (`SerializerFn`, `DeserializerFn`, analysis-result variants); `FormatInfos` registry and many object/array conversion helpers.
- Dependencies/integration/risk: heavily depends on LLVM JSON, registry infrastructure, and friend/private-field access; correctness rests on many paired encode/decode helpers staying structurally symmetric, with registry coverage determining which analyses/summaries can round-trip.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Serialization/SerializationFormat.h`
- Purpose: abstract serialization interface plus privileged helper accessors and generic analysis-result registry machinery.
- Important symbols: virtual read/write API for all summary/result forms, `makeEntityId`, generated private-field getters via `PrivateFieldNames.def`, `AnalysisResultRegistryGenerator`, `FormatInfoEntry`.
- Dependencies/integration/risk: template registry is sophisticated and relies on static initialization plus raw function pointers for plugin safety; comments show careful handling of shared-library visibility and duplicate registration.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Serialization/SerializationFormatRegistry.h`
- Purpose: registry facade for discovering and instantiating serialization formats.
- Important symbols: `isFormatRegistered`, `makeFormat`, `printAvailableFormats`, `SerializationFormatRegistry`.
- Dependencies/integration/risk: built atop `llvm::Registry`; comments describe the required anchor/force-link pattern, so missing linker anchors is a practical deployment failure mode.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/SummaryData/LUSummaryConsumer.h`
- Purpose: consumes LU entity summaries and builds higher-level `SummaryData` objects through registered builders.
- Important symbols: `LUSummaryConsumer::run()` overload set, private `build` overloads, `LUDataIterator`.
- Dependencies/integration/risk: mutates/consumes `LUSummary::Data` as analyses are built, so data is single-use; API intentionally distinguishes permissive “all available” mode from strict named/type-safe modes.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/SummaryData/SummaryData.h`
- Purpose: minimal polymorphic base for whole-program summary-derived data objects.
- Important symbols: `SummaryData` with only virtual destructor.
- Dependencies/integration/risk: deliberately carries no query API, forcing consumers onto concrete subclasses.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/SummaryData/SummaryDataBuilder.h`
- Purpose: typed/untyped builder abstraction for converting LU entity summaries into `SummaryData`.
- Important symbols: `SummaryDataBuilderBase` lifecycle (`addSummary`, `finalize`, `takeData`) and typed `SummaryDataBuilder<DataT, SummaryT>` with downcasting bridge and `getData()`.
- Dependencies/integration/risk: uses static assertions to enforce naming/type conventions; unique_ptr downcast bridge assumes correct registry pairing between `SummaryT` and incoming `EntitySummary` kind.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/SummaryData/SummaryDataBuilderRegistry.h`
- Purpose: registry for `SummaryDataBuilder` implementations with automatic name derivation.
- Important symbols: `SummaryDataBuilderRegistry::Add`, `contains`, `instantiate`.
- Dependencies/integration/risk: uses `llvm::Registry`; automatic naming removes manual mismatch risk, but static registration/force-link concerns remain.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/SummaryData/SummaryDataStore.h`
- Purpose: owned map of `SummaryData` objects keyed by `SummaryName`.
- Important symbols: `contains`, typed and untyped `get`, typed and untyped `take`, internal `Data` map.
- Dependencies/integration/risk: integrates with `ErrorBuilder` for absent-data failures; `take` erases entries, so store access patterns are partly move-only.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/SummaryData/SummaryDataTraits.h`
- Purpose: compile-time trait checking that a `SummaryData` subclass exposes static `summaryName()`.
- Important symbols: `HasSummaryName`, `HasSummaryName_v`.
- Dependencies/integration/risk: SFINAE-based convention enforcement used by store/builder templates; only validates return type existence, not semantic uniqueness.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Support/ErrorBuilder.h`
- Purpose: fluent helper for constructing contextual `llvm::Error`s and fatal reports.
- Important symbols: `create`, `wrap`, `context`, `build`, static `fatal`, `ContextStack`.
- Dependencies/integration/risk: depends on `llvm::formatv` and `llvm::Error`; context ordering is intentionally reversed at output time, and `wrap` requires a failing error object by precondition.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Support/FormatProviders.h`
- Purpose: `llvm::format_provider` specializations so SSAF model types format cleanly with `llvm::formatv`.
- Important symbols: providers for `EntityId`, `EntityLinkage(Type)`, `BuildNamespace(Kind)`, `EntityName`, `SummaryName`, `AnalysisName`.
- Dependencies/integration/risk: thin adapter layer over stream operators; keeps `ErrorBuilder`/diagnostics readable without each call site manually stringifying values.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/TUSummary/EntitySummary.h`
- Purpose: polymorphic base for per-entity summary payloads extracted from a TU.
- Important symbols: `EntitySummary::getSummaryName()`, helper alias `DerivesFromEntitySummary`.
- Dependencies/integration/risk: summary-kind identity is runtime virtual rather than CRTP/static-only, enabling storage in generic containers.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/TUSummary/ExtractorRegistry.h`
- Purpose: registry utilities for TU extractors.
- Important symbols: `isTUSummaryExtractorRegistered`, `makeTUSummaryExtractor`, `printAvailableTUSummaryExtractors`, `TUSummaryExtractorRegistry`.
- Dependencies/integration/risk: registry entries are keyed by summary name and constructed with a `TUSummaryBuilder&`; comments again emphasize anchor-based force-linking.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/TUSummary/TUSummary.h`
- Purpose: decoded per-translation-unit store of entity IDs, linkage, and entity summaries.
- Important symbols: `TUSummary`, fields `TUNamespace`, `IdTable`, `LinkageTable`, `Data`.
- Dependencies/integration/risk: mainly a passive data container manipulated by builder/serializer/friend classes.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/TUSummary/TUSummaryBuilder.h`
- Purpose: mutation API for populating a `TUSummary`.
- Important symbols: `addEntity`, templated `addSummary`, private `addSummaryImpl`.
- Dependencies/integration/risk: template comment explains a subtle ownership-preservation trick to avoid losing a `unique_ptr` when insertion fails; duplicate-summary handling is therefore a key behavior.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/TUSummary/TUSummaryExtractor.h`
- Purpose: ASTConsumer base for extractors that register entities and attach summaries during TU traversal.
- Important symbols: `addEntity`, `addEntityForReturn`, protected `SummaryBuilder`.
- Dependencies/integration/risk: depends on `NamedDecl`/`FunctionDecl` mapping to `EntityName`; atomic entity+linkage creation is centralized here for extractor subclasses.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisBase.h`
- Purpose: minimal common base for all whole-program analyses, regardless of whether they consume summaries or other analyses.
- Important symbols: `AnalysisBase`, internal `Kind` tag, virtual `getAnalysisName`, `getDependencyNames`, `takeResult`.
- Dependencies/integration/risk: driver relies on the internal kind tag instead of RTTI-heavy API branching.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisDriver.h`
- Purpose: top-level executor that takes an `LUSummary`, resolves dependency order, runs analyses, and returns a `WPASuite`.
- Important symbols: `run()` overloads, static `toposort`, `execute`, `executeSummaryAnalysis`, `executeDerivedAnalysis`.
- Dependencies/integration/risk: central orchestration point bridging registries, LU data, and analysis results; strict vs exhaustive run modes are explicitly documented, and dependency/cycle handling correctness is crucial.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisName.h`
- Purpose: strong typedef for whole-program analysis/result identity.
- Important symbols: `AnalysisName`, string-backed comparison and `str()`, stream operator.
- Dependencies/integration/risk: kept distinct from `SummaryName` to separate result graphs from per-entity summary types.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisRegistry.h`
- Purpose: unified registry for both summary and derived analyses.
- Important symbols: `AnalysisRegistry::Add`, `contains`, `names`, `instantiate`, internal global name list.
- Dependencies/integration/risk: uses `llvm::Registry<AnalysisBase>` plus an explicit duplicate-registration guard that fatals; global static initialization ordering is handled via function-local static vector.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisResult.h`
- Purpose: minimal polymorphic base for whole-program analysis outputs.
- Important symbols: `AnalysisResult`.
- Dependencies/integration/risk: concrete subclasses must supply static `analysisName()` by convention, enforced elsewhere via traits.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisTraits.h`
- Purpose: compile-time trait checking that a type exposes static `analysisName()`.
- Important symbols: `HasAnalysisName`, `HasAnalysisName_v`.
- Dependencies/integration/risk: used across analysis templates and stores to enforce naming convention with SFINAE.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/DerivedAnalysis.h`
- Purpose: typed/untyped framework for fixpoint-style analyses derived from prior whole-program results.
- Important symbols: `DerivedAnalysisBase` lifecycle (`initialize`, iterative `step`, `finalize`) and template `DerivedAnalysis<ResultT, DepResultTs...>` with dependency-name generation and typed dispatch.
- Dependencies/integration/risk: driver must supply a topologically sorted dependency map; missing deps trigger fatal errors, so registry/driver consistency is assumed rather than recovered from.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/SummaryAnalysis.h`
- Purpose: typed/untyped framework for analyses that reduce per-entity summaries into whole-program results.
- Important symbols: `SummaryAnalysisBase` (`getSummaryName`, `initialize`, `add`, `finalize`) and template `SummaryAnalysis<ResultT, EntitySummaryT>`.
- Dependencies/integration/risk: driver retains ownership of entity summaries and passes const references, allowing multiple analyses over the same LU data if driver policy supports it.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/WPASuite.h`
- Purpose: final bundle returned by `AnalysisDriver`, containing the `EntityIdTable` and produced `AnalysisResult`s.
- Important symbols: `getIdTable`, typed/untyped `contains`, typed/untyped `get`, private `Data` map.
- Dependencies/integration/risk: no mutation API after construction; absent-result lookups surface structured `ErrorBuilder` failures.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Frontend/TUSummaryExtractorFrontendAction.h`
- Purpose: wrapper frontend action that injects SSAF extractor AST consumers alongside an existing action.
- Important symbols: `TUSummaryExtractorFrontendAction`, overridden `CreateASTConsumer`.
- Dependencies/integration/risk: integration point between normal frontend pipelines and TU-summary extraction; correctness depends on consumer composition order with the wrapped action.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/SSAFBuiltinForceLinker.h`
- Purpose: declares anchor references that force builtin SSAF formats, extractors, and analyses to stay linked.
- Important symbols: extern/static anchor pairs for JSON format, analysis registry, unsafe-buffer usage, pointer flow, and call graph support.
- Dependencies/integration/risk: classic static-registration retention mechanism; adding new builtins requires updating this header or registrations may disappear under dead-strip/link-time GC.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/SSAFForceLinker.h`
- Purpose: umbrella include for force-linking SSAF builtins.
- Important symbols: sole include of `SSAFBuiltinForceLinker.h`.
- Dependencies/integration/risk: intentionally tiny indirection layer; inclusion site determines whether static registrations remain reachable.

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Tool/Utils.h`
- Purpose: shared CLI/tooling utilities for SSAF binaries.
- Important symbols: `getToolName`, `fail` overloads, `loadPlugins`, `initTool`, and `FormatFile` with `fromInputPath`/`fromOutputPath`.
- Dependencies/integration/risk: couples tools to command-line parsing and format-registry resolution; `FormatFile` validation defers some failures (notably read-time open errors) by design.

## `sources/llvm-project/clang/include/clang/Sema/AnalysisBasedWarnings.h`
- Purpose: sema worker object that runs CFG/dataflow-based warnings and tracks analysis statistics.
- Important symbols: `AnalysisBasedWarnings`, nested `Policy`, `IssueWarnings` overloads, `registerVarDeclWarning`, `getPolicyInEffectAt`, statistics counters, `LSStats`.
- Dependencies/integration/risk: integrates with `Sema`, `FunctionScopeInfo`, lifetime-safety analysis, and whole-TU warning state; visited-function bookkeeping and deferred var-decl diagnostics indicate nontrivial interprocedural/stateful behavior.

## `sources/llvm-project/clang/include/clang/Sema/Attr.h`
- Purpose: helper utilities for Sema attribute handling, mostly subject classification and low-friction attribute application.
- Important symbols: subject predicates (`isFuncOrMethodForAttrSubject`, `hasDeclarator`, `hasFunctionProto`, etc.), parameter/result accessors, `checkAttrMutualExclusion`, `handleSimpleAttribute`, `handleSimpleAttributeOrDiagnose`.
- Dependencies/integration/risk: depends on many AST decl/type classes and `SemaBase`; the second `checkAttrMutualExclusion` overload visibly calls `Diag(...)` instead of `S.Diag(...)`, which looks like a compile-time hazard if instantiated.

## `sources/llvm-project/clang/include/clang/Sema/CMakeLists.txt`
- Purpose: generates Sema-side attribute helper `.inc` files from `../Basic/Attr.td` via `clang_tablegen`.
- Important symbols/config: targets `ClangAttrTemplateInstantiate`, `ClangAttrParsedAttrKinds`, `ClangAttrIsTypeDependent`, `ClangAttrSpellingListIndex`, `ClangAttrParsedAttrImpl`.
- Dependencies/integration/risk: build-time dependency on attribute TableGen schema; changes to `Attr.td` fan out here, and missing/generated-file mismatches break attribute parsing/sema glue.

## `sources/llvm-project/clang/include/clang/Sema/CXXFieldCollector.h`
- Purpose: tracks field declarations during nested C++ class parsing.
- Important symbols: `CXXFieldCollector`, `Fields`, `FieldCount`, `StartClass`, `Add`, `getCurNumFields`, `getCurFields`, `FinishClass`.
- Dependencies/integration/risk: simple stack discipline mirrors nested class entry/exit; misuse of `StartClass`/`FinishClass` pairing would corrupt parent/child field views.

## `sources/llvm-project/clang/include/clang/Sema/CleanupInfo.h`
- Purpose: tiny state object for whether an expression requires `ExprWithCleanups` and whether those cleanups have side effects.
- Important symbols: `exprNeedsCleanups`, `cleanupsHaveSideEffects`, `setExprNeedsCleanups`, `reset`, `mergeFrom`.
- Dependencies/integration/risk: purely local value object; `mergeFrom`’s OR semantics make it suitable for accumulating subexpression cleanup state.

## `sources/llvm-project/clang/include/clang/Sema/CodeCompleteConsumer.h`
- Purpose: the main code-completion surface: priorities, contexts, completion strings, result modeling, overload modeling, allocators, and consumer interface.
- Important symbols: completion priority enums, `SimplifiedTypeClass`, `CodeCompletionContext`, `CodeCompletionString`/`Chunk`, `CodeCompletionAllocator`, `CodeCompletionBuilder`, `CodeCompletionResult`, `CodeCompleteConsumer`, `PrintingCodeCompleteConsumer`, comment helpers.
- Dependencies/integration/risk: deeply integrated with AST, Sema, Preprocessor, libclang cursor kinds, and fix-it machinery; many packed flags and unions optimize memory but make invariants subtle, especially around result kind discrimination and completion-string ownership.

## `sources/llvm-project/clang/include/clang/Sema/CodeCompleteOptions.h`
- Purpose: compact bitfield configuration for code-completion behavior.
- Important symbols/config: `IncludeMacros`, `IncludeCodePatterns`, `IncludeGlobals`, `IncludeNamespaceLevelDecls`, `IncludeBriefComments`, `LoadExternal`, `IncludeFixIts`, plus defaults in the constructor.
- Dependencies/integration/risk: consumed by `CodeCompleteConsumer`; defaults favor globals/namespace decls and external loading, so callers must opt out explicitly for leaner completion passes.

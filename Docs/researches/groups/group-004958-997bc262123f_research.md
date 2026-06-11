## `sources/llvm-project/clang/lib/Parse/Parser.cpp`
- Purpose: central Clang parser implementation glue between `Preprocessor`, parser state, and `Sema`; handles top-level declarations, function definitions, scope management, recovery, annotation, code completion, and module/import parsing.
- Important symbols/config: `Parser::Initialize`, `ParseTopLevelDecl`, `ParseExternalDeclaration`, `ParseFunctionDefinition`, `SkipUntil`, `TryAnnotateName`, `TryAnnotateTypeOrScopeToken`, `BalancedDelimiterTracker`; state fields like `SkipFunctionBodies`, `TemplateParameterDepth`, `OpenMPDirectiveParsing`, `OpenACCDirectiveParsing`, ObjC/MSVC/Borland/C++20 module language gates.
- Dependencies/integration: tightly coupled to `Preprocessor` token stream, `Sema` actions, `Scope`, diagnostics, AST type lookup, template/module support, and code completion callbacks; this file is the control-plane for many parser subroutines declared elsewhere.
- Risks/study notes: many recovery paths mutate token annotations and scope state, so invariants around `Tok`, cached tokens, and `Actions.CurScope` are critical; several comments note deliberate limitations (`CallGraph`-style issues do not apply here, but delayed template parsing, ObjC stash, and module recovery are partial/heuristic behaviors worth tracing).

## `sources/llvm-project/clang/lib/Rewrite/CMakeLists.txt`
- Purpose: builds `clangRewrite` from `HTMLRewrite.cpp`, `Rewriter.cpp`, and `TokenRewriter.cpp`.
- Important config: links LLVM `Support` component plus `clangBasic` and `clangLex`; no extra generated sources or optional deps are declared here.
- Integration/risk: establishes the rewrite library boundary; if a source gains new AST/Sema dependencies, this file may need corresponding `LINK_LIBS` updates.

## `sources/llvm-project/clang/lib/Rewrite/HTMLRewrite.cpp`
- Purpose: converts source buffers into HTML with escaping, line numbering, syntax highlighting, macro-expansion highlighting, and optional header/footer generation.
- Important symbols: `HighlightRange`, `EscapeText`, `AddLineNumbers`, `AddHeaderFooterInternalBuiltinCSS`, `SyntaxHighlight`, `HighlightMacros`, and `RelexRewriteCache` for caching highlight spans.
- Dependencies/integration: uses `Rewriter` edit buffers, `SourceManager`, raw `Lexer`, `Preprocessor`, `TokenConcatenation`, and HTML/CSS emitted inline; syntax highlighting re-lexes raw tokens, macro highlighting reuses a mutated `Preprocessor`.
- Risks/study notes: macro highlighting uses `const_cast<Preprocessor&>` and temporarily swaps diagnostics/pragmas, which is explicitly called a “huge hack”; formatting logic is offset-based, so correctness depends on stable file-local offsets and careful ordering of rewrites.

## `sources/llvm-project/clang/lib/Rewrite/Rewriter.cpp`
- Purpose: core text-rewrite engine for file-backed source edits, range sizing, rewritten text extraction, indentation-aware insertion, and writing changed files back to disk.
- Important symbols: `getRangeSize`, `getRewrittenText`, `getEditBuffer`, `InsertText`, `InsertTextAfterToken`, `RemoveText`, `ReplaceText`, `IncreaseIndentation`, `overwriteChangedFiles`.
- Dependencies/integration: relies on `SourceManager`, `Lexer::MeasureTokenLength`, LLVM `RewriteBuffer`, and `writeToOutput`; buffers are keyed by `FileID` and mapped back through source offsets.
- Risks/study notes: operations only work on “rewritable” locations in a single file; range math must account for prior edits via `RewriteBuffer::getMappedOffset`; `overwriteChangedFiles` explicitly disables LLVM sandboxing for output, which is operationally sensitive.

## `sources/llvm-project/clang/lib/Rewrite/TokenRewriter.cpp`
- Purpose: token-oriented rewrite helper that tokenizes a file in raw/whitespace-preserving mode and lets callers insert synthetic tokens before existing ones.
- Important symbols: `TokenRewriter` constructor, `AddToken`, `AddTokenBefore`, `RemapIterator`; storage is `TokenList` plus `TokenAtLoc`.
- Dependencies/integration: uses raw `Lexer`, `ScratchBuffer`, `SourceManager`, and `Token`; complements text rewriting with a token list abstraction.
- Risks/study notes: inserted tokens are given `tok::unknown` and are not relexed into precise token kinds; location-to-iterator mapping assumes unique token locations and uses a linear/list-plus-map design the code itself labels “horrible”.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/CMakeLists.txt`
- Purpose: builds the SSAF analyses library aggregating call graph, pointer-flow, entity-pointer-level, unsafe-buffer, and shared analysis helpers.
- Important config: links `clangAST`, `clangAnalysis`, `clangBasic`, and `clangScalableStaticAnalysisFrameworkCore`; empty `DEPENDS`.
- Integration/risk: this is the main analysis-side aggregation point; adding analyses requires both source registration here and runtime registry hooks in the implementation files.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/CallGraph/CallGraphExtractor.cpp`
- Purpose: TU-summary extractor that converts Clang’s `CallGraph` into SSAF `CallGraphSummary` records per callable entity.
- Important symbols: `CallGraphExtractor::HandleTranslationUnit`, `handleCallGraphNode`, registry registration via `TUSummaryExtractorRegistry::Add`, anchor `CallGraphExtractorAnchorSource`.
- Dependencies/integration: builds on `clang::CallGraph`, `AnalysisDeclContext::getFunctionName`, `TUSummaryExtractor::addEntity`, and `TUSummaryBuilder::addSummary`.
- Risks/study notes: code asserts away known `CallGraph` limitations: no primary templates, no indirect calls, no ObjC message calls; virtual methods are separated into `VirtualCallees` instead of `DirectCallees`.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/CallGraph/CallGraphJSONFormat.cpp`
- Purpose: JSON serializer/deserializer for `CallGraphSummary`.
- Important symbols: `serialize`, `deserialize`, error message templates, `CallGraphJSONFormatInfo`, registry registration for `JSONFormat::FormatInfo`.
- Dependencies/integration: uses SSAF `EntityId` JSON conversion callbacks, `ErrorBuilder`, LLVM JSON arrays/objects, and summary-name-based format registration.
- Risks/study notes: schema is strict and field-name driven (`pretty_name`, `direct_callees`, `virtual_callees`, `def`); deserialization performs contextual error wrapping, so this file is a good reference for expected SSAF JSON validation style.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/EntityPointerLevel/EntityPointerLevel.cpp`
- Purpose: translates pointer/array expressions and declarations into SSAF `EntityPointerLevel` sets, modeling “which entity is this pointer expression based on, at what indirection level”.
- Important symbols: `EntityPointerLevelTranslator`, `translateEntityPointerLevel`, `createEntityPointerLevel`, `incrementPointerLevel`, `buildEntityPointerLevel`; visitor handlers for `BinaryOperator`, `UnaryOperator`, `CallExpr`, `ArraySubscriptExpr`, `DeclRefExpr`, `MemberExpr`, conditionals, etc.
- Dependencies/integration: depends on AST node classes, `TUSummaryExtractor::addEntity` / `addEntityForReturn`, and shared helpers like `hasPtrOrArrType` and `makeErrAtNode`.
- Risks/study notes: unsupported expression kinds become hard errors, not “unknown” results; address-of decrements pointer level and can create temporary level-0 results later filtered elsewhere; direct-call returns are modeled, indirect calls collapse to empty sets.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/EntityPointerLevel/EntityPointerLevelFormat.cpp`
- Purpose: JSON encoding/decoding helpers for `EntityPointerLevel`, sets, and maps.
- Important symbols: `entityPointerLevelToJSON`, `entityPointerLevelFromJSON`, `entityPointerLevelSetToJSON`, `entityPointerLevelMapToJSON`, and matching `FromJSON` functions.
- Dependencies/integration: layered on top of SSAF `JSONFormat` entity-ID conversion callbacks and shared JSON error helpers.
- Risks/study notes: encodes each pointer-level as a 2-element JSON array `[EntityIdObject, PtrLevel]`; map encoding is a flat alternating array `[id, set, id, set, ...]`, so consumers must preserve pair alignment.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/PointerFlow/PointerFlow.cpp`
- Purpose: tiny value-layer helpers for `PointerFlowEntitySummary`.
- Important symbols: `buildPointerFlowEntitySummary`, `getEdges`.
- Dependencies/integration: wraps internal storage shape (`EdgeSet`) behind simple factory/accessor functions used by formatters and analyses.
- Risks/study notes: intentionally minimal; semantics of `EdgeSet` are defined by extractor/format code, not here.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/PointerFlow/PointerFlowAnalysis.cpp`
- Purpose: whole-program analysis that lifts per-entity pointer-flow summaries into an aggregate `PointerFlowAnalysisResult`, with JSON result serialization.
- Important symbols: `serializePointerFlowAnalysisResult`, `deserializePointerFlowAnalysisResult`, `PointerFlowAnalysis` subclass of `SummaryAnalysis`, registry entries for analysis result JSON and analysis execution.
- Dependencies/integration: consumes `PointerFlowEntitySummary`, `edgeSetToJSON`, `AnalysisRegistry`, `SummaryAnalysis`, and `JSONFormat::AnalysisResultRegistry`.
- Risks/study notes: analysis is a straightforward union-by-entity, not a transitive closure; JSON uses a flat alternating `[EntityId, EdgesArray]` structure like other SSAF maps.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/PointerFlow/PointerFlowExtractor.cpp`
- Purpose: extracts pointer-assignment/data-flow edges from AST contributors into `PointerFlowEntitySummary`.
- Important symbols: `PointerFlowMatcher`, `matchesStmt`, `matchesDecl`, `matchesInitializerList`, helper functions for record/array initializer lists, `PointerFlowTUSummaryExtractor`.
- Dependencies/integration: composes `translateEntityPointerLevel`, `createEntityPointerLevel`, contributor discovery via `findContributors`/`findMatchesIn`, and `TUSummaryBuilder`.
- Risks/study notes: only explicit, mostly direct flows are modeled; unsupported cases include records with base classes in initializer-list handling; constructor operator calls may skip the implicit object argument; extraction failures are escalated via fatal error paths.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/PointerFlow/PointerFlowFormat.cpp`
- Purpose: JSON format support for pointer-flow summaries and edge sets.
- Important symbols: `edgeSetToJSON`, `edgeSetFromJSON`, `summaryToJSON`, `summaryFromJSON`, `PointerFlowJSONFormatInfo`.
- Dependencies/integration: depends on `EntityPointerLevelFormat` and summary factory/accessor functions from `PointerFlow.cpp`.
- Risks/study notes: each edge entry is encoded as `[src, dest, dest, ...]` and requires at least two elements; malformed arrays fail hard during decode.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/SSAFAnalysesCommon.cpp`
- Purpose: shared utilities for JSON diagnostics plus AST traversal helpers to find SSAF “contributors” and scan facts within each contributor.
- Important symbols: `describeJSONValue` overloads, `ContributorFinder`, `ContributorFactFinder`, `findContributors`, `findMatchesIn`, `makeEntityNameErr`.
- Dependencies/integration: uses `DynamicRecursiveASTVisitor`, `DynTypedNode`, AST decl/stmt classes, and is reused by pointer-flow and unsafe-buffer extractors.
- Risks/study notes: contributor scanning intentionally skips nested callable/record descendants to avoid double-accounting, and skips lambda internals with a TODO about missing capture-flow edges.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/SSAFAnalysesCommon.h`
- Purpose: declares shared SSAF analysis helpers and small templates.
- Important symbols: `makeErrAtNode`, `makeSawButExpectedError`, `hasPtrOrArrType`, `findContributors`, `findMatchesIn`, `makeEntityNameErr`.
- Dependencies/integration: header-level glue between AST, LLVM JSON, and SSAF analysis implementations.
- Risks/study notes: `hasPtrOrArrType` checks canonical type with `isa<PointerType, ArrayType>` only, so higher-level analyses inherit that exact notion of pointer-like storage.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/UnsafeBufferUsage/UnsafeBufferUsage.cpp`
- Purpose: tiny helper layer for `UnsafeBufferUsageEntitySummary`.
- Important symbols: `buildUnsafeBufferUsageEntitySummary`, `getUnsafeBuffers`.
- Dependencies/integration: mirrors the minimal wrapper style used by pointer-flow summaries.
- Risks/study notes: semantics live in extractor/analysis code; this file is only construction/access plumbing.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/UnsafeBufferUsage/UnsafeBufferUsageAnalysis.cpp`
- Purpose: defines two WPA stages: a no-op summary aggregation for unsafe buffers and a derived reachability analysis over pointer-flow edges.
- Important symbols: serializers/deserializers for `UnsafeBufferUsageAnalysisResult` and `UnsafeBufferReachableAnalysisResult`, `UnsafeBufferUsageAnalysis`, `UnsafeBufferReachableAnalysis`, registry hooks.
- Dependencies/integration: depends on `EntityPointerLevelFormat`, `PointerFlowAnalysisResult`, `SummaryAnalysis`, `DerivedAnalysis`, and shared map JSON helpers.
- Risks/study notes: reachability is implemented as a simple DFS over all entity subgraphs, scanning every entity’s edge set for each visited node; correctness is simple, but scalability may be dominated by repeated global map iteration.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/UnsafeBufferUsage/UnsafeBufferUsageExtractor.cpp`
- Purpose: TU-summary extractor that finds unsafe pointer expressions using Clang’s `UnsafeBufferUsage` analysis and translates them into SSAF entity/pointer-level summaries.
- Important symbols: `UnsafeBufferUsageTUSummaryExtractor::extractEntitySummary`, `HandleTranslationUnit`, registry/anchor symbols.
- Dependencies/integration: uses `matchUnsafePointers`, contributor traversal from `findMatchesIn`, and `translateEntityPointerLevel`.
- Risks/study notes: translation failures abort extraction; level-0 results from address-of expressions are filtered out explicitly, so this extractor assumes only positive pointer levels represent actionable unsafe buffers.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/UnsafeBufferUsage/UnsafeBufferUsageFormat.cpp`
- Purpose: JSON serializer/deserializer for `UnsafeBufferUsageEntitySummary`.
- Important symbols: `SummarySerializationKey = "UnsafeBuffers"`, `serialize`, `deserializeImpl`, `UnsafeBufferUsageJSONFormatInfo`.
- Dependencies/integration: depends on `EntityPointerLevelFormat`, summary factory/accessor functions, and `JSONFormat` registration.
- Risks/study notes: schema is a single-key object whose value is an array of encoded `EntityPointerLevel`s; decoding is strict and positional.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/CMakeLists.txt`
- Purpose: top-level build entry for SSAF subcomponents.
- Important config: adds `Analyses`, `Core`, `Frontend`, `Plugins`, and `Tool` subdirectories.
- Integration/risk: this is the SSAF build composition root; the visible subset here focuses on `Analyses` and `Core`, but this file shows the broader framework layering.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/ASTEntityMapping.cpp`
- Purpose: maps AST declarations to stable SSAF `EntityName`s based on Clang USRs plus suffix conventions.
- Important symbols: `getEntityName`, `getEntityNameForReturn`; suffix `1..n` for parameters, suffix `"0"` for function returns.
- Dependencies/integration: uses `clang::index::generateUSRForDecl`, `EntityName`, and AST decl filtering.
- Risks/study notes: implicit decls, builtins, unsupported decl kinds, and decls without a USR are dropped; parameter identity depends on parent function USR plus function-scope index, so USR stability is foundational.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/CMakeLists.txt`
- Purpose: builds the SSAF core library containing model types, serialization, extractor/analysis registries, entity linking, and driver utilities.
- Important config: links `clangAST` and `clangUnifiedSymbolResolution`; source list shows core subsystems like `EntityLinker`, `Serialization/JSONFormat`, `TUSummary`, `WholeProgramAnalysis`.
- Integration/risk: this library is the backbone for the analysis-side code above; missing source registration here would break runtime registry discovery and serialization support.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/EntityLinker/EntityLinker.cpp`
- Purpose: links TU summaries into a link-unit summary by resolving per-TU entity IDs/namespaces, merging summary payloads, and patching embedded entity references.
- Important symbols: `resolveNamespace`, `resolveEntity`, `resolve`, `merge`, `patch`, `link`; `Output.IdTable`, `Output.LinkageTable`, `ProcessedTUNamespaces`.
- Dependencies/integration: depends on encoded summary abstractions (`TUSummaryEncoding`, `EntitySummaryEncoding`), `EntityName`, `EntityLinkage`, `NestedBuildNamespace`, and `ErrorBuilder`.
- Risks/study notes: `Internal`/`None` linkage collisions are treated as fatal logic/data corruption, while `External` collisions are allowed; patching assumes every referenced old ID exists in the resolution table, making encoder/decoder consistency essential.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Model/BuildNamespace.cpp`
- Purpose: implements comparison, construction, and printing for build-namespace model types.
- Important symbols: `BuildNamespace::makeCompilationUnit`, `NestedBuildNamespace::makeCompilationUnit`, relational operators, `operator<<`.
- Dependencies/integration: uses internal string conversions from `ModelStringConversions.h` and supports namespace qualification logic used by the linker.
- Risks/study notes: ordering/equality are tuple/vector based, so these types are safe as map keys if header declarations match this implementation.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Model/EntityId.cpp`
- Purpose: stream-printing for `EntityId`.
- Important symbols: `operator<<(raw_ostream&, const EntityId&)`.
- Dependencies/integration: mainly supports diagnostics/debug output across the core framework.
- Risks/study notes: minimal file; semantics of `EntityId` indexing come from the header/table implementation, not here.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Model/EntityIdTable.cpp`
- Purpose: maps `EntityName` to stable `EntityId` values inside a summary context.
- Important symbols: `getId`, `contains`, `forEach`; IDs are allocated as `Entities.size()` before insertion and existing IDs are reused on duplicate names.
- Dependencies/integration: foundational for entity resolution in extraction, serialization, and link-time merging.
- Risks/study notes: table is name-to-id only in this visible implementation; iteration order is map order, not insertion order, which matters for any consumer assuming deterministic but lexical traversal.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Model/EntityLinkage.cpp`
- Purpose: equality and printing support for `EntityLinkage`.
- Important symbols: `operator==`, `operator!=`, and stream printers for `EntityLinkageType` and `EntityLinkage`.
- Dependencies/integration: uses string conversion helpers and is consumed heavily by linker diagnostics.
- Risks/study notes: no logic beyond representation; meaning of linkage categories is enforced in linker code.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Model/EntityName.cpp`
- Purpose: value-type implementation for SSAF entity names, including qualification with nested build namespaces.
- Important symbols: constructor, comparison operators, `makeQualified`, `operator<<`.
- Dependencies/integration: central naming primitive spanning AST mapping, ID tables, and entity linking.
- Risks/study notes: identity is tuple-based over `USR`, `Suffix`, and `Namespace`; qualification returns a copy, so callers must retain the returned value.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Model/SummaryName.cpp`
- Purpose: stream-printing for `SummaryName`.
- Important symbols: `operator<<`.
- Dependencies/integration: used in diagnostics and likely registry/debug output.
- Risks/study notes: minimal representation file.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/ModelStringConversions.h`
- Purpose: internal canonical string conversions for model enums used in serialization and display.
- Important symbols: `buildNamespaceKindToString` / `FromString`, `entityLinkageTypeToString` / `FromString`.
- Dependencies/integration: shared by model printers and JSON serialization code; keeps enum-string mapping centralized.
- Risks/study notes: any schema or display change here affects serialization compatibility; unknown strings map to `std::nullopt`, not diagnostics.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/JSONEntitySummaryEncoding.cpp`
- Purpose: generic JSON entity-summary patcher that rewrites embedded entity-ID objects according to an old→new ID table during TU-linking.
- Important symbols: `patchEntityIdObject`, `patchRegularObject`, `patchObject`, `patchValue`, `patch`.
- Dependencies/integration: works on raw `llvm::json::Value` trees and relies on the JSON entity-ID sentinel key (`JSONEntityIdKey`) plus `JSONFormat` helpers.
- Risks/study notes: patching is schema-agnostic but convention-dependent: any JSON object with the entity-ID key is treated as an entity-ID object and must have size 1; nested arrays/objects are recursively traversed.

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/JSONEntitySummaryEncoding.h`
- Purpose: declaration of the opaque JSON-backed `EntitySummaryEncoding` implementation used by SSAF JSON serialization.
- Important symbols: `JSONEntitySummaryEncoding`, private constructor storing `llvm::json::Value Data`, override `patch`.
- Dependencies/integration: friend access from `JSONFormat`; bridges analysis-specific JSON blobs with linker patching logic.
- Risks/study notes: public surface is intentionally tiny because callers should treat encoded summaries opaquely; all mutation semantics are concentrated in the `.cpp` patch walker.

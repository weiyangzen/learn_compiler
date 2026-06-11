## `sources/llvm-project/clang/unittests/Lex/LexerTest.cpp`
- Purpose: broad regression/behavior suite for `clang::Lexer`, `Preprocessor`, macro-expansion source mapping, token splitting, header-guard detection, raw lexing, token navigation, and HLSL/pp-adjacent utility APIs.
- Important symbols: `LexerTest` fixture builds `FileManager`/`SourceManager`/`TargetInfo`/`Preprocessor`; helpers `CreatePP`, `Lex`, `CheckLex`, `MainFileIsMultipleIncludeGuarded`, `getSourceText`.
- Key coverage: `Lexer::getSourceText`, `makeFileCharRange`, `isAtStart/EndOfMacroExpansion`, `getImmediateMacroName`, `SplitToken`, `Stringify`, `findNextToken`, `findPreviousToken`, `GetBeginningOfToken`, `findEndOfIdentifierContinuation`, `ComputePreamble`, `getRawToken`, include-guard recognition.
- Dependencies: heavy on `clang/Lex/*`, `clang/Basic/*`, token kinds, `MacroArgs`/`MacroInfo`, `llvm::Annotations`, gtest/gmock.
- Integration role: validates lexer/preprocessor contracts relied on by parser, diagnostics, macro tooling, source-to-source tools, and module/preamble infrastructure.
- Risks/study notes: many assertions depend on exact token indices and exact source-location semantics, so these tests are sensitive to lexer/preprocessor internal changes; notable edge cases include split `>>`, escaped newlines, token-paste ranges, multi-macro expansion boundaries, and memory/file-ID bookkeeping for predefines.

## `sources/llvm-project/clang/unittests/Lex/ModuleDeclStateTest.cpp`
- Purpose: verifies `Preprocessor` module-state tracking for C++20 named modules and mixed import forms.
- Important symbols: `CheckNamedModuleImportingCB` (`PPCallbacks::moduleImport`), `ModuleDeclStateTest::getPreprocessor`, `preprocess`.
- Key coverage: `isInNamedModule`, `isInNamedInterfaceUnit`, `isInImplementationUnit`, `getNamedModuleName`, `isImportingCXXNamedModules`; cases include interface units, implementation units, partitions, global module fragment, normal TUs, Objective-C `@import`, and mixed import syntax.
- Dependencies: `Preprocessor`, `PPCallbacks`, `HeaderSearch`, `LangOptions::setLangDefaults`, `Language::{CXX, ObjCXX}`.
- Integration role: ensures preprocessing state used by module parsing/callback consumers is correct before semantic processing.
- Risks/study notes: callback only expects named-module imports (`Imported == nullptr` asserted here); the fixture mutates `LangOpts` based on language mode, so extending coverage likely needs care around module flags and search configuration.

## `sources/llvm-project/clang/unittests/Lex/ModuleMapTest.cpp`
- Purpose: regression test for module-map extern-module path normalization.
- Important symbols: `InterceptorFS` records VFS `status()` lookups; `ModuleMapTest::loadRoot`; test `ExternModuleRelativeLookupPathIsNormalized`.
- Dependencies: `ModuleMap`, `HeaderSearch`, `SourceManager`, LLVM VFS/path utilities.
- Integration role: checks that chained relative `extern module` references do not accumulate `..` segments or produce unbounded path growth during module-map loading.
- Risks/study notes: tightly scoped to lookup-path normalization rather than semantic module-map correctness; it inspects basename coverage and absence of `".."` at lookup time, so path handling regressions should surface quickly.

## `sources/llvm-project/clang/unittests/Lex/NoTrivialPPDirectiveTracerTest.cpp`
- Purpose: tests `Preprocessor::hasSeenNoTrivialPPDirective()` classification of trivial vs non-trivial preprocessor directives.
- Important symbols: `NoTrivialPPDirectiveTracerTest` fixture with in-memory VFS/search path setup; tests for `#include`, `#define`, `#undef`, `#if defined`, and many pragma/line-like trivial directives.
- Dependencies: `Preprocessor`, `HeaderSearch`, in-memory VFS, language defaults.
- Integration role: exercises preprocessor-side directive tracing likely used by caching/preamble or incremental-processing heuristics.
- Risks/study notes: the “trivial” set is policy-heavy and easy to regress when new directives or pragma handlers are added; include test needs explicit fake header plus current-directory search path wiring.

## `sources/llvm-project/clang/unittests/Lex/PPCallbacksTest.cpp`
- Purpose: validates `PPCallbacks` payloads for includes, conditionals, pragma callbacks, and file-not-found hooks.
- Important symbols: callback stubs `InclusionDirectiveCallbacks`, `CondDirectiveCallbacks`, `PragmaOpenCLExtensionCallbacks`, `PragmaMarkCallbacks`; fixture helpers for source extraction and callback execution.
- Key coverage: include filename ranges for quoted/angled/macro/stringized/concatenated/trigraph forms; file characteristic kinds; `FileNotFound` and chained `EmbedFileNotFound`; OpenCL extension pragma callback; `#pragma mark`; conditional-expression source ranges for `#if`/`#elif`.
- Dependencies: lexer/preprocessor stack, `Parser`/`Sema`/`ASTContext` for OpenCL pragma-handler registration, LLVM path helpers.
- Integration role: protects the callback ABI used by tooling, dependency scanners, diagnostics consumers, and pragma-aware frontends.
- Risks/study notes: exact `CharSourceRange` extraction is source-location-sensitive; OpenCL test depends on parser-side pragma registration, not just the preprocessor; `EmbedFileNotFoundChained` explicitly checks `PPChainedCallbacks` behavior.

## `sources/llvm-project/clang/unittests/Lex/PPConditionalDirectiveRecordTest.cpp`
- Purpose: tests `PPConditionalDirectiveRecord`, which records conditional-directive regions and answers range/region queries.
- Important symbols: `PPConditionalDirectiveRecordTest`, `PPConditionalDirectiveRecord`, methods `rangeIntersectsConditionalDirective` and `areInDifferentConditionalDirectiveRegion`.
- Dependencies: standard `Preprocessor` setup with `PPCallbacks`.
- Integration role: validates bookkeeping that can support refactoring/source analysis over conditional-compilation structure.
- Risks/study notes: assertions rely on exact token order from a crafted source; semantics distinguish “crosses a directive boundary” from “spans different directive regions,” so future refactors must preserve both query contracts.

## `sources/llvm-project/clang/unittests/Lex/PPDependencyDirectivesTest.cpp`
- Purpose: tests lightweight dependency-directive scanning and embed/include callback behavior.
- Important symbols: `IncludeCollector`, `EmbedCollector`, custom `TestDependencyDirectivesGetter` implementing `DependencyDirectivesGetter`, `scanSourceForDependencyDirectives`.
- Key coverage: macro-guard optimization only suppresses reinclusion for a pure guard header; headers with extra trailing tokens remain re-entered. Separate test records `#embed` and `__has_embed` file discoveries.
- Dependencies: `DependencyDirectivesScanner`, `Preprocessor`, `PPCallbacks`, VFS-backed `FileManager`, `llvm/Testing/Support/Error.h`.
- Integration role: exercises fast dependency scanning paths likely used by build-system dependency discovery and embed handling.
- Risks/study notes: the test encodes subtle include-guard policy; `EmbedCollector` normalizes leading `./`, so path formatting matters; custom getter retains token/directive storage to keep returned `ArrayRef` alive.

## `sources/llvm-project/clang/unittests/Lex/PPMemoryAllocationsTest.cpp`
- Purpose: crude performance/regression guard on preprocessor allocator growth per macro definition.
- Important symbols: `PPMemoryAllocationsTest`, generated million-`#define` source, `PP.getPreprocessorAllocator().getBytesAllocated()`.
- Dependencies: standard `Preprocessor` stack and `llvm::raw_string_ostream`.
- Integration role: watches memory footprint of macro-definition storage, not correctness.
- Risks/study notes: threshold (`<130` bytes/define) is heuristic and target/platform-commented; output goes to `llvm::errs()` for manual inspection; this is sensitive to allocator/layout changes and may be noisy across architectures.

## `sources/llvm-project/clang/unittests/Parse/CMakeLists.txt`
- Purpose: defines `ParseTests` unit-test target.
- Important configuration: source list only contains `ParseHLSLRootSignatureTest.cpp`; links `clangAST`, `clangBasic`, `clangLex`, `clangParse`, `clangSema`, plus `clangTesting` and LLVM testing libs/components `FrontendHLSL`, `Support`.
- Integration role: shows this parse test target explicitly needs both parser/sema and HLSL frontend support.
- Risks/study notes: if HLSL root-signature parsing grows dependencies, this target is the place that must be updated.

## `sources/llvm-project/clang/unittests/Parse/ParseHLSLRootSignatureTest.cpp`
- Purpose: exhaustive parser/lexer regression suite for HLSL root-signature parsing.
- Important symbols: `ExpectedDiagConsumer` tracks a single expected diagnostic; fixture builds minimal `Preprocessor`, `ASTContext`, and `StringLiteral` wrapper; tested class is `hlsl::RootSignatureParser`.
- Key coverage: valid parsing of descriptor tables, static samplers, sampler/root flags, root constants, root descriptors, numeric literal forms, trailing commas, and root-signature version-dependent defaults (`V1_0` vs `V1_1`); invalid parsing checks expected `diag::err_*` codes for syntax, missing/repeated params, invalid enums, overflow/underflow, and duplicate root flags.
- Dependencies: `LexHLSLRootSignature`, `ParseHLSLRootSignature`, DXBC/HLSL enums (`llvm::dxbc`, `llvm::hlsl::rootsig`), diagnostics, AST string-literal support.
- Integration role: directly guards the HLSL root-signature mini-language frontend and its mapping into DXBC-compatible semantic structures.
- Risks/study notes: tests assert concrete defaults/enum combinations, so ABI-like semantic changes are tightly constrained; `ExpectedDiagConsumer` only validates the first diagnostic, so multi-error behavior is intentionally not covered here.

## `sources/llvm-project/clang/unittests/Rewrite/CMakeLists.txt`
- Purpose: defines `RewriteTests` unit-test target.
- Important configuration: builds `RewriterTest.cpp`; links `clangFrontend`, `clangRewrite`, `clangSerialization`, `clangTooling`; LLVM component `Support`.
- Integration role: minimal target for rewrite-core behavior using AST/tooling infrastructure.
- Risks/study notes: no explicit `clangBasic`/`clangAST` listed because pulled transitively via linked libraries.

## `sources/llvm-project/clang/unittests/Rewrite/RewriterTest.cpp`
- Purpose: small behavioral tests for `clang::Rewriter` text extraction/replacement across range types.
- Important symbols: `RangeTypeTest` helper builds an `ASTUnit`, initializes `Rewriter`, and derives `CharSourceRange`, token range, and `SourceRange` over the same source span.
- Key coverage: `getRewrittenText` and `ReplaceText` semantics before/after insert/remove edits; distinguishes exact char ranges vs token/source ranges.
- Dependencies: `Rewriter`, `tooling::buildASTFromCode`.
- Integration role: protects source-rewrite APIs used by refactoring and codegen tools from off-by-one/range interpretation regressions.
- Risks/study notes: all ranges remain anchored in original source coordinates even after edits; these tests are specifically about how rewritten text is projected through stale original ranges.

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/ASTEntityMappingTest.cpp`
- Purpose: tests SSAF entity-name extraction from AST declarations.
- Important symbols: `getEntityName`, `getEntityNameForReturn`, helper finders from `FindDecl.h`, matcher-based lookup for implicit decls/builtins.
- Key coverage: supported decl kinds (`FunctionDecl`, `VarDecl`, `ParmVarDecl`, `RecordDecl`, `FieldDecl`), unsupported/null cases, builtin functions, implicit lambda record decls, function-return entities, and redeclaration stability.
- Dependencies: SSAF core mapping header, AST matchers, tooling AST construction.
- Integration role: entity mapping is foundational for all SSAF summaries keyed by stable entity identity.
- Risks/study notes: tests confirm unsupported entities intentionally yield `std::nullopt`; redeclaration consistency is important because summaries and link-time merges depend on canonical naming.

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Analyses/CallGraph/CallGraphExtractorTest.cpp`
- Purpose: tests SSAF call-graph extraction into TU summaries.
- Important symbols: custom matchers `DefinedAt`, `HasPrettyName`, `HasNoDirectCallees`, `HasNoVirtualCallees`; fixture `CallGraphExtractorTest`; lookup helper `findSummary`.
- Key coverage: direct vs transitive calls, virtual calls, mixed direct/virtual calls, duplicate callees deduped in sets, declarations-only exclusion, method/static method handling, indirect-call omission, ObjC message omission, definition-location capture, and pretty-name capture.
- Dependencies: SSAF `CallGraphSummary`, extractor registry/builder, AST matchers/tooling, LLVM `Expected`, gmock custom matchers.
- Integration role: validates extractor output shape before whole-program analysis consumes it.
- Risks/study notes: virtual dispatch is intentionally imprecise (`Base::virt` only); function-pointer and ObjC message sends currently contribute no callees; pretty-name spelling for templates is explicitly incomplete.

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Analyses/PointerFlow/PointerFlowTest.cpp`
- Purpose: extensive extractor tests for SSAF pointer-flow summaries at TU level.
- Important symbols: `FindEntityByName` variant (`StringRef`, `CXXCtorOfNumParms`, `LambdaOfVar`), `PointerFlowTest`, `makeEdges`, `PointerFlowEntitySummary`.
- Key coverage: assignments, subscripts, pointer arithmetic, member writes, calls/default args/ctors/delegating ctors/base inits, initializers and init-lists, return-flow edges, lambda-local summaries, and deliberate omission of indirect-call flow.
- Dependencies: SSAF pointer-flow analysis headers, extractor registry, AST traversal/matching helpers, tooling AST construction.
- Integration role: defines the local transfer facts that later whole-program pointer-flow analysis aggregates.
- Risks/study notes: tests encode pointer-level semantics precisely (`EntityPointerLevel`), so extractor changes can break many expectations; nested definitions assign facts to the closest contributor; indirect calls are a known gap rather than a bug here.

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Analyses/PointerFlow/PointerFlowWPATest.cpp`
- Purpose: tests whole-program aggregation of per-entity pointer-flow summaries.
- Important symbols: `PointerFlowWPATest`, manual `LUSummary` construction, `insertSummary`, `runAnalysisForResult`, `PointerFlowAnalysisResult`.
- Dependencies: SSAF WPA driver/suite, LU summary/model classes, `buildPointerFlowEntitySummary`.
- Integration role: verifies WPA preserves per-entity edge maps across one or more summaries without extractor involvement.
- Risks/study notes: these are aggregation tests only; no cross-entity propagation or fixpoint behavior is exercised here, just presence/shape of stored edge sets.

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Analyses/UnsafeBufferUsage/UnsafeBufferUsageTest.cpp`
- Purpose: tests SSAF extractor for identifying unsafe buffer/pointer usages in a contributor’s body or initializer.
- Important symbols: `UnsafeBufferUsageTest`, `UnsafeBufferUsageEntitySummary`, `makeSet`, `getEntitySummary`, `getEntityIdForReturn`.
- Key coverage: subscripting, pointer arithmetic, inc/dec, assignments, multi-level pointers, conditionals/casts/comma/paren expressions, array params, function returns, member access, default args, global/field/ctor/init-list initializers, nested definitions, and explicit non-cases like string literals and address-of-only expressions.
- Dependencies: SSAF unsafe-buffer analysis headers, entity-pointer-level model, extractor registry, AST/tooling helpers.
- Integration role: collects unsafe-buffer facts per entity for later WPA/reachability analyses.
- Risks/study notes: ownership is intentionally “closest contributor”; indirect calls are mostly ignored; pointer-level precision matters (`p` vs `*p` vs `arr` dimensionality), so tests are sensitive to AST normalization rules.

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Analyses/UnsafeBufferUsage/UnsafeBufferUsageWPATest.cpp`
- Purpose: tests whole-program aggregation of unsafe-buffer summary sets.
- Important symbols: `UnsafeBufferUsageWPATest`, manual `LUSummary` population, `buildUnsafeBufferUsageEntitySummary`, `UnsafeBufferUsageAnalysisResult`.
- Dependencies: SSAF WPA driver/suite and core model types.
- Integration role: confirms per-entity unsafe-buffer sets survive WPA packaging for downstream analyses.
- Risks/study notes: like the pointer-flow WPA test, this is storage/aggregation coverage only, not propagation between entities.

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/BuildNamespaceTest.cpp`
- Purpose: unit tests for SSAF namespace scoping/value types and their formatting.
- Important symbols: `BuildNamespace`, `NestedBuildNamespace`, `BuildNamespaceKind`, `makeCompilationUnit`, `makeQualified`.
- Dependencies: SSAF format providers, LLVM `formatv`, raw_ostream.
- Integration role: `BuildNamespace` participates in entity identity across TU/LU scopes, so equality and formatting stability matter.
- Risks/study notes: tests cover empty/single/multiple nesting and stream/format providers, which implies these types are expected in diagnostics/debug output as stable human-readable strings.

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/CMakeLists.txt`
- Purpose: defines the `ClangScalableAnalysisTests` test target for SSAF.
- Important configuration: uses `add_distinct_clang_unittest`; aggregates extractor, model, serialization, registry, frontend, WPA, and analysis tests. Links SSAF-specific libraries plus `clangAST`, `clangASTMatchers`, `clangFrontend`, `clangSerialization`, `clangTooling`; LLVM components `FrontendOpenMP`, `Support`.
- Integration role: shows SSAF tests are built as a consolidated suite spanning both TU-level and whole-program components.
- Risks/study notes: the file list documents subsystem boundaries and test organization; adding new SSAF subsystems likely requires explicit inclusion here.

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/EntityIdTableTest.cpp`
- Purpose: tests SSAF `EntityIdTable` identity allocation and iteration.
- Important symbols: `EntityIdTable::getId`, `contains`, `forEach`.
- Key coverage: idempotent ID assignment, distinct IDs for distinct `EntityName`s, namespace-sensitive identity, empty/non-empty iteration.
- Dependencies: SSAF `EntityName`, `EntityId`, `BuildNamespace`.
- Integration role: this table is the stable bridge from semantic entity names to compact IDs used by all summaries.
- Risks/study notes: namespace participation in identity is explicitly required; iteration correctness matters because other tests/analyses traverse the table to recover entities.

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/EntityIdTest.cpp`
- Purpose: tests `EntityId` value semantics and formatting.
- Important symbols: comparison operators, format provider, stream output; helper `isNonNegativeInteger`.
- Dependencies: `EntityId`, `EntityIdTable`, format providers, LLVM formatting/ostream.
- Integration role: ensures IDs are comparable/orderable for map/set use and printable for diagnostics/tests.
- Risks/study notes: ordering is only tested generically, not against specific numeric values, which is appropriate if allocation order may vary.

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/EntityLinkageTest.cpp`
- Purpose: tests SSAF `EntityLinkage` wrapper and `EntityLinkageType` enum behavior.
- Important symbols: `EntityLinkage`, `EntityLinkageType::{None, Internal, External}`.
- Dependencies: SSAF format providers, LLVM formatting/ostream.
- Integration role: linkage metadata is part of link-unit modeling and WPA identity/linking decisions.
- Risks/study notes: this is a pure value-type test suite; formatting coverage suggests linkage objects are intended to appear directly in debug/test output.

## `sources/llvm-project/clang/include/clang/Tooling/StandaloneExecution.h`
- Purpose: declares `StandaloneToolExecutor`, a `ToolExecutor` implementation that runs `FrontendAction`s sequentially over selected translation units, effectively wrapping `ClangTool`.
- Important symbols: `ExecutorName`, two constructors (`CompilationDatabase`-based and `CommonOptionsParser`-based), multi-action `execute(...)`, `setDiagnosticConsumer`, `mapVirtualFile`, `getFiles`, `getExecutionContext`, `getToolResults`.
- Dependencies/config: pulls in `ArgumentsAdjusters.h` and `Execution.h`; default execution behavior is documented as chaining strip-output, syntax-only, and strip-dependency-file adjusters. Owns `ExecutionContext`, `InMemoryToolResults`, and optionally `CommonOptionsParser`.
- Integration role: adapter layer for tooling frontends that want `ToolExecutor` abstraction but still rely on `ClangTool` execution and shared `FileManager`.
- Risks/study notes: comment explicitly says this is temporary wrapper design; behavior differences vs. other executors likely concentrate in argument adjustment and result collection. `std::optional<CommonOptionsParser>` implies move-only ownership semantics matter for construction paths.

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/BuildTree.h`
- Purpose: public construction/synthesis API for clang’s experimental concrete syntax tree.
- Important symbols: `buildSyntaxTree`, `createLeaf` overloads, `createTree`, `createEmptyStatement`, `deepCopyExpandingMacros`.
- Dependencies: requires `ASTContext`, `TokenBufferTokenManager`, `Nodes.h`, and `Tree.h`; token synthesis depends on `tok::TokenKind` and token spelling management.
- Integration role: bridge from AST plus token buffer into mutable syntax tree nodes allocated in `Arena`; also provides factory helpers for synthesized nodes not backed by original source.
- Risks/study notes: copied nodes are explicitly detached and non-original; macro-expansion handling is central enough to get a dedicated deep-copy API, suggesting ordinary mutation/rewrite paths are sensitive to macro-backed source.

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/CMakeLists.txt`
- Purpose: drives TableGen generation for syntax node metadata/class declarations.
- Important configuration: generates `Nodes.inc` with `-gen-clang-syntax-node-list` and `NodeClasses.inc` with `-gen-clang-syntax-node-classes`, both from `Nodes.td`.
- Dependencies: build-time dependency on `clang_tablegen` and the `Nodes.td` schema.
- Integration role: generated `.inc` files are included by `Nodes.h`; enum members and generated node classes must stay aligned with the hand-written hierarchy.
- Risks/study notes: any `Nodes.td` change is ABI/source-shaping for downstream includes. Broken generation would desynchronize `NodeKind` ranges and `classof` logic.

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/Mutations.h`
- Purpose: declares high-level mutation APIs over syntax trees plus conversion back to textual replacements.
- Important symbols: `computeReplacements(...)` and `removeStatement(...)`.
- Dependencies: `tooling::Replacements`, `TokenBufferTokenManager`, `TranslationUnit`, and mutable syntax node classes.
- Integration role: mutation layer atop `Tree`/`Nodes`, intended to transform syntax trees and then serialize changes as source edits.
- Risks/study notes: `removeStatement` requires `S->canModify() == true`; modifiability is a core guardrail likely tied to macro boundaries and range mapping correctness.

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/Nodes.h`
- Purpose: main hand-authored declaration surface for syntax-tree node kinds, roles, and many concrete node accessors for C/C++/ObjC grammar constructs.
- Important symbols: `NodeKind`, `NodeRole`, generated includes `Nodes.inc`/`NodeClasses.inc`, and numerous node classes such as `Statement`, `Declaration`, `Declarator`, `CallArguments`, `IfStatement`, `SimpleDeclaration`, `ParametersAndQualifiers`.
- Dependencies: builds on `Tree.h` and generated TableGen output; many accessors rely on shared `NodeRole` semantics rather than bespoke storage.
- Integration role: typed API used by tree builders, mutators, and refactoring tools to inspect syntax with more fidelity than AST nodes alone.
- Risks/study notes: comments repeatedly note nullable accessors on optional/erroneous syntax and incomplete coverage (`Unknown*` nodes, TODO/FIXME markers). `ABSTRACT_NODE` range checks depend on `NodeKind` ordering staying consistent with generated definitions.

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/Nodes.td`
- Purpose: TableGen source defining the syntax node catalog and grammar-shaped child-role metadata.
- Important symbols/config: declares external nodes (`Statement`, `Declaration`, etc.), `Sequence` nodes like `ParenExpression`, `CallExpression`, `IdExpression`, `MemberExpression`, literal-node variants, and unconstrained name-specifier variants.
- Dependencies: includes `Syntax.td`; generated outputs feed `Nodes.inc` and `NodeClasses.inc`.
- Integration role: declarative schema for generated node lists/classes and role/type expectations in fixed-child sequence nodes.
- Risks/study notes: still hybrid with hand-written code; comments say migration is incomplete. Some definitions contain FIXME notes, e.g. string literals should really be lists of tokens, so consumers should not assume grammar coverage is final.

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/Syntax.td`
- Purpose: meta-model for syntax node generation, defining archetypes and grammar constraints rather than concrete language nodes.
- Important symbols: `Syntax`, `Optional`, `AnyToken`, `Token`, `Keyword`, `NodeType`, `External`, `Alternatives`, `Unconstrained`, `Role`, `Sequence`.
- Dependencies: pure TableGen schema layer consumed by `Nodes.td`.
- Integration role: establishes the generation vocabulary that CMake/TableGen use to produce syntax node declarations and type relationships.
- Risks/study notes: explicitly missing a list archetype (`FIXME: add list archetype`), so current list support is partly hand-authored elsewhere. Sequence invariants record role/type expectations but comments note not all invariants are enforced.

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/TokenBufferTokenManager.h`
- Purpose: concrete `TokenManager` backed by `syntax::TokenBuffer`.
- Important symbols: constructor from `TokenBuffer`, `LangOptions`, `SourceManager`; RTTI-style `classof`; `getText`, `getToken`, `sourceManager`, `tokenBuffer`; private `lexBuffer` for synthesized buffers.
- Dependencies: `TokenManager.h`, `Tokens.h`, LLVM `StringLiteral`, `DenseMap`.
- Integration role: adapts token-buffer storage into the generic token interface expected by `syntax::Leaf` dumping, building, and mutation code; also owns extra token storage for synthesized content.
- Risks/study notes: `Key` is reinterpreted to `const syntax::Token*`, so lifetime/stability of token storage is critical. EOF text special-casing is explicitly a workaround.

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/TokenManager.h`
- Purpose: abstract token access interface used by the syntax-tree layer.
- Important symbols: virtual `kind()`, `using Key = uintptr_t`, virtual `getText(Key)`.
- Dependencies: minimal, only LLVM string support and integer types.
- Integration role: decouples `syntax::Leaf`/tree logic from a specific token representation, enabling different token backends beyond `TokenBuffer`.
- Risks/study notes: `Key` is intentionally opaque and backend-defined; consumers must not assume pointer identity unless they know the concrete subclass.

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/Tokens.h`
- Purpose: token collection and mapping subsystem between spelled source tokens and preprocessor-expanded tokens.
- Important symbols: `FileRange`, `Token`, `TokenBuffer`, `Expansion`, `tokenize(...)`, `TokenCollector`, plus helpers like `spelledTokensTouching`, `spelledIdentifierTouching`.
- Dependencies: `SourceManager`, `LangOptions`, lexer token kinds, `Preprocessor`, LLVM containers/maps.
- Integration role: foundational source-location/token mapping layer for syntax trees and refactorings, especially around macro-aware rewriting and AST-to-source range recovery.
- Risks/study notes: macro mappings are partial by design; comments document unsupported/approximate cases, especially macro arguments and token splitting (`>>`). Many APIs rely on sorted mappings and file-local invariants, so subtle preprocessing cases are likely failure points.

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/Tree.h`
- Purpose: core in-memory representation of syntax trees, including allocation, node identity, child/sibling links, and list utilities.
- Important symbols: `Arena`, `Node`, `Leaf`, `Tree`, `List`, `NodeKind`, `NodeRole`, `isOriginal`, `canModify`, dump/assert APIs, child iterators, low-level child replacement/append helpers.
- Dependencies: `TokenManager`, LLVM allocator and iterator facade, token kinds.
- Integration role: shared substrate for all syntax nodes declared in `Nodes.h`, used by builders and mutation implementations.
- Risks/study notes: nodes are arena-allocated with destructors never called; ownership/lifetime is one-way. Mutation is intentionally restricted to friend implementations, and `canModify`/`Original` flags show rewrite safety and provenance are first-class invariants.

## `sources/llvm-project/clang/include/clang/Tooling/ToolExecutorPluginRegistry.h`
- Purpose: defines the registry alias for pluggable `ToolExecutorPlugin`s.
- Important symbols: `using ToolExecutorPluginRegistry = llvm::Registry<ToolExecutorPlugin>;` and extern template declaration for the registry instantiation.
- Dependencies: `clang/Tooling/Execution.h`, `llvm/Support/Registry.h`, `CLANG_TEMPLATE_ABI`.
- Integration role: centralizes plugin discovery/registration for tooling executor backends.
- Risks/study notes: very thin header; behavior depends on `ToolExecutorPlugin` contract elsewhere. ABI/export handling matters because registry template instantiation is declared externally.

## `sources/llvm-project/clang/include/clang/Tooling/Tooling.h`
- Purpose: main public standalone-tooling API: action factories, single-invocation helpers, AST builders, `ToolInvocation`, and `ClangTool`.
- Important symbols: `ToolAction`, `FrontendActionFactory`, `newFrontendActionFactory` overloads, `runToolOnCode*`, `buildASTFromCode*`, `ToolInvocation`, `ClangTool`, `getAbsolutePath`, `addTargetAndModeForProgramName`, `addExpandedResponseFiles`, `newInvocation`.
- Dependencies: AST/frontend driver types, compilation database, VFS/file management, argument adjusters, diagnostics, driver compilation.
- Integration role: primary orchestration layer used by standalone clang-based tools, tests, editors, and refactoring utilities.
- Risks/study notes: command-line semantics and builtin-header discovery depend on `CommandLine[0]` and `ToolName`; virtual-file mapping and argument adjustment are core extension points. `ClangTool` shares `FileManager` across TUs, which affects caching and virtual file lifetime.

## `sources/llvm-project/clang/include/clang/Tooling/Transformer/MatchConsumer.h`
- Purpose: defines functional and object-oriented abstractions for computations over AST matcher results.
- Important symbols: `template <typename T> using MatchConsumer`, `notBoundError`, `ifBound`, abstract `MatchComputation<T>` with `eval(...)` and `toString()`.
- Dependencies: AST matcher result types, LLVM `Expected`/`Error`.
- Integration role: base abstraction for Transformer components such as range selectors, stencils, edit generators, and metadata generators.
- Risks/study notes: error propagation is deliberately non-fatal for interactive use. `MatchComputation` exists as a richer successor to plain `MatchConsumer`, so both styles coexist.

## `sources/llvm-project/clang/include/clang/Tooling/Transformer/Parsing.h`
- Purpose: declares parser support for textual Transformer DSL fragments, currently only `RangeSelector`.
- Important symbols: `parseRangeSelector(StringRef Input)`.
- Dependencies: `RangeSelector.h`, matcher types, LLVM error handling.
- Integration role: enables string-based construction of selector logic, likely for tests, configs, or interactive tooling.
- Risks/study notes: grammar is intentionally restricted; no escapes for node IDs and no `charRange` syntax, so it is not a complete textual mirror of the C++ API.

## `sources/llvm-project/clang/include/clang/Tooling/Transformer/RangeSelector.h`
- Purpose: source-range combinator library over bound AST nodes.
- Important symbols: `RangeSelector`, `charRange`, `enclose`, `merge`, `before`, `after`, `between`, `node`, `statement`, `member`, `name`, `callArgs`, `constructExprArgs`, `statements`, `initListElements`, `elseBranch`, `expansion`.
- Dependencies: AST matchers, `CharSourceRange`, `MatchConsumer`.
- Integration role: standard selector vocabulary used by rewrite rules and stencils to target exact source spans.
- Risks/study notes: many selectors depend on source-location validity and macro-expansion interpretation. Deprecated `range(...)` overloads show API migration toward `enclose`.

## `sources/llvm-project/clang/include/clang/Tooling/Transformer/RewriteRule.h`
- Purpose: core rewrite-rule definition layer for Transformer, including edits, edit generators, metadata, rule composition, and matcher synthesis hooks.
- Important symbols: `EditKind`, `Edit`, `ASTEdit`, `EditGenerator`, `TextGenerator`, `RewriteRuleBase`, `RewriteRuleWith<T>`, `makeRule`, `applyFirst`, `rewriteDescendants`, `addInclude`, `changeTo`, `remove`, `insertBefore/After`, `stripMetadata`, `RootID`.
- Dependencies: AST matchers, `AtomicChange`, `MatchConsumer`, `RangeSelector`, LLVM `Any`, vectors, errors.
- Integration role: declarative IR between matcher results and concrete text/include edits; consumed by `Transformer`.
- Risks/study notes: conflict detection is intentionally delegated to consumers/`AtomicChange`. Several APIs are dual-purpose low-level/public, and metadata plus edit generation can fail independently. `buildMatchers` forbids `QualType`/`Type`-only matchers for rewrite applicability.

## `sources/llvm-project/clang/include/clang/Tooling/Transformer/SourceCode.h`
- Purpose: helper APIs for extracting and validating source text/ranges for refactoring.
- Important symbols: `maybeExtendRange`, `getExtendedRange`, `getAssociatedRange`, `getText`, `getExtendedText`, `validateEditRange`, `validateRange`, `getFileRangeForEdit`, `getFileRange`.
- Dependencies: `ASTContext`, `SourceManager`, token kinds, LLVM error handling.
- Integration role: lower-level source-manipulation substrate used by selectors, builders, and rewrite validation.
- Risks/study notes: macro-expansion support is explicitly limited but present; comments document edit-vs-read range validation differences. Associated-comment selection depends on `-fparse-all-comments`.

## `sources/llvm-project/clang/include/clang/Tooling/Transformer/SourceCodeBuilders.h`
- Purpose: utilities to analyze expressions and synthesize idiomatic replacement source strings.
- Important symbols: `reallyIgnoreImplicit`, `mayEverNeedParens`, `needParensAfterUnaryOperator`, `isKnownPointerLikeType`, `buildParens`, `buildDereference`, `buildAddressOf`, deprecated `buildDot`/`buildArrow`, `buildAccess`, `PLTClass`.
- Dependencies: `ASTContext`, `Expr`, type inspection.
- Integration role: supports stencil/text generation that must preserve parsing and idiomatic member access in rewritten code.
- Risks/study notes: parenthesization is conservative because target context is unknown. Pointer-like recognition is hardcoded to known library types, so behavior is heuristic and can lag new wrappers.

## `sources/llvm-project/clang/include/clang/Tooling/Transformer/Stencil.h`
- Purpose: code-generation abstraction for producing source fragments or diagnostics from matcher bindings.
- Important symbols: `StencilInterface`, `Stencil`, `cat/catVector`, `expression`, `deref`, `maybeDeref`, `addressOf`, `maybeAddressOf`, `access`, `ifBound`, `selectBound`, `run`, `describe`, `dPrint`.
- Dependencies: AST matcher/result types, `MatchComputation`, `RangeSelector`.
- Integration role: the text-generation half of Transformer rules, feeding `TextGenerator`/replacement construction.
- Risks/study notes: implemented as shared immutable polymorphic objects for cheap copying. `describe` and `dPrint` serve different audiences: user-facing diagnostics vs. debug-oriented printing.

## `sources/llvm-project/clang/include/clang/Tooling/Transformer/Transformer.h`
- Purpose: runtime engine that binds `RewriteRule`s to `MatchFinder` callbacks and turns rule edits into `AtomicChange`s.
- Important symbols: type-erased `detail::TransformerImpl`, `TransformerResult<T>`, `Transformer`, `registerMatchers`, `run`, `detail::WithMetadataImpl`, `convertToAtomicChanges`, `populateMetadata`.
- Dependencies: AST matchers, `AtomicChange`, `RewriteRule`, LLVM error handling.
- Integration role: execution adapter from declarative Transformer rules into clang matcher traversal and change emission.
- Risks/study notes: empty-edit matches are skipped only for `void` metadata; metadata-bearing rules still fire. Overlapping edits surface as conversion errors, not silent merges.

## `sources/llvm-project/clang/include/clang/UnifiedSymbolResolution/USRGeneration.h`
- Purpose: declares USR (Unified Symbol Resolution) generation helpers for decls, types, macros, Objective-C entities, enums, and modules.
- Important symbols: `getUSRSpacePrefix`, `generateUSRForDecl`, `generateUSRForMacro`, `generateUSRForType`, Objective-C fragment generators, module USR/full-fragment generators.
- Dependencies: AST and source primitives, `LangOptions`, `Module`, LLVM string/output types.
- Integration role: shared symbol-identity API for indexing, cross-reference, and tooling features that need stable symbol keys.
- Risks/study notes: several overloads accept `LangOptions`, so language-mode details can affect generated USRs. APIs often return `bool` as error/ignore status rather than `Expected`, so callers must check conventions carefully.

## `sources/llvm-project/clang/lib/APINotes/APINotesFormat.h`
- Purpose: binary format definition for serialized API notes files.
- Important symbols/config: `API_NOTES_SIGNATURE`, `VERSION_MAJOR`, `VERSION_MINOR = 40`, block IDs (`CONTROL_BLOCK_ID`, `IDENTIFIER_BLOCK_ID`, etc.), record layouts using `llvm::BCRecordLayout`, stored-key structs (`StoredObjCSelector`, `ContextTableKey`, `SingleDeclTableKey`), and `DenseMapInfo` specializations.
- Dependencies: `clang/APINotes/Types.h`, LLVM bitcode convenience APIs, `PointerEmbeddedInt`, hashing/DenseMap.
- Integration role: ABI-critical contract between API notes compiler/writer and reader.
- Risks/study notes: comments explicitly require block IDs to never be renumbered without major-version bump; even minor format changes must increment `VERSION_MINOR`. DenseMap empty/tombstone encodings are part of in-memory lookup correctness, not on-disk format.

## `sources/llvm-project/clang/lib/APINotes/APINotesManager.cpp`
- Purpose: implements discovery, compilation, loading, caching, and lookup of API notes files from source `.apinotes` inputs.
- Important symbols/flow: `APINotesManager` ctor/dtor, `loadAPINotes` overloads (from file or buffer), `findAPINotesFile`, `loadFrameworkAPINotes`, `getCurrentModuleAPINotes`, `loadCurrentModuleAPINotes`, `findAPINotes`; uses `Readers` cache and `CurrentModuleReaders`.
- Dependencies: `APINotesReader`, YAML compiler, diagnostics, `FileManager`, `SourceManager`, `Module`, path utilities, `Statistic`.
- Integration role: runtime loader between source locations/modules and available API notes metadata, including framework/public/private header conventions.
- Risks/study notes: current implementation recompiles source API notes to binary in memory before immediately deserializing; comments call this inefficient. Search/caching logic is path-sensitive and handles framework/private-module naming heuristics, so incorrect directory layout or naming can silently suppress metadata except for diagnostics in some cases.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/SymbolManager.h`
- Defines the static analyzer’s symbolic value model: region-backed/data symbols (`SymbolRegionValue`, `SymbolConjured`, `SymbolDerived`, `SymbolExtent`, `SymbolMetadata`) plus expression nodes (`SymbolCast`, `UnarySymExpr`, `BinarySymExprImpl` with `SymIntExpr`/`IntSymExpr`/`SymSymExpr`).
- Core mechanics are LLVM interning and structural identity: every class exposes `Profile`, `SymExprAllocator` assigns stable `SymbolID`s, and `SymbolManager::acquire` uniquifies nodes in a `FoldingSet`; `SymbolManager` also tracks checker-added symbol liveness dependencies.
- Integration/risk notes: `SymbolReaper` is the dead-symbol sweep interface used by store/environment infrastructure and checker metadata; many constructors assert `isValidTypeForSymbol`, but `SymbolCast` explicitly tolerates `void` targets for taint handling. The `ImutContainerInfo<SymbolRef>` specialization is important for deterministic ordering across ASLR.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/Symbols.def`
- X-macro inventory for `SymExpr` kinds; it centralizes concrete symbols, abstract symbols, and contiguous kind ranges.
- Important groupings are `BINARYSYMEXPRS` (`IntSymExprKind`..`SymSymExprKind`) and `SYMBOLS` (`SymbolConjuredKind`..`SymbolRegionValueKind`), which support `classof(Kind)` range checks in headers like `SymbolManager.h`.
- Study note: changes here are ABI/API-shaping for enum layout and must stay synchronized with any code that depends on contiguous kind ranges.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/WorkList.h`
- Declares the analyzer exploration queue abstraction used by `CoreEngine`; `WorkListUnit` bundles `ExplodedNode*`, `BlockCounter`, optional `CFGBlock*`, and next statement index.
- `WorkList` is a strategy interface with `enqueue`/`dequeue` and factory constructors for DFS/BFS/unexplored-first variants; it also carries the current `BlockCounter`.
- Risk/integration: `enqueue(ExplodedNode*)` asserts the node is not at `PostStmtKind`, so callers must respect engine phase invariants.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Frontend/AnalysisConsumer.h`
- Frontend hook for running analyzer passes through an `ASTConsumer`; `AnalysisASTConsumer` extends `ASTConsumer` with analyzer-specific extension points.
- Key integration points are `AddDiagnosticConsumer` for `PathDiagnosticConsumer` outputs and `AddCheckerRegistrationFn` for statically linked non-tree checkers using plugin-style registration.
- `CreateAnalysisConsumer(CompilerInstance&)` is the construction entry point from the frontend layer into analyzer execution.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Frontend/AnalyzerHelpFlags.h`
- Declares CLI/help printers for analyzer-facing introspection: checker help, enabled checker list, analyzer config list, and checker config list.
- Depends on `CompilerInstance` where checker availability/configuration is context-sensitive.
- Pure frontend utility surface; behavior lives elsewhere.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Frontend/CheckerRegistry.h`
- Declares the frontend-side checker registry that collects available checkers, packages, dependencies, and option metadata before populating a `CheckerManager`.
- Important APIs: `addChecker`, `addDependency`, `addWeakDependency`, `addCheckerOption`, `addPackage`, `initializeRegistry`, `initializeManager`, and `validateCheckerOptions`; templated `addChecker<T>` routes through `initializeManager<CheckerManager, T>`.
- Integration/risk: this is the plugin boundary. The header documents required plugin exports and version string rules; dependency ordering matters because enabled checkers are preserved in insertion order.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Frontend/FrontendActions.h`
- Defines analyzer frontend actions: `AnalysisAction` for normal analyzer AST consumption, and `ParseModelFileAction` for parsing external model files against an existing TU context.
- `ParseModelFileAction` stores parsed function bodies in `llvm::StringMap<Stmt*>` and reports `isModelParsingAction() = true`, signaling special frontend handling.
- Risk/study note: model files are explicitly not standalone; they depend on reused AST/type context from the main translation unit.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Frontend/ModelConsumer.h`
- `ModelConsumer` is the AST consumer used for analyzer model files; it collects function-definition bodies into a `StringMap<Stmt*>`.
- Main hook is `HandleTopLevelDecl`, so top-level declaration filtering/collection happens incrementally during parse.
- Integration role is narrow but important: it is the sink paired with `ParseModelFileAction`.

## `sources/llvm-project/clang/include/clang/Support/Compiler.h`
- Defines Clang export/visibility annotation macros (`CLANG_ABI`, `CLANG_TEMPLATE_ABI`, `CLANG_EXPORT_TEMPLATE`, `CLANG_ABI_NOT_EXPORTED`) on top of LLVM compiler support.
- Behavior varies by build mode and platform: static builds disable exports, Windows uses `dllimport`/`dllexport`, ELF/Mach-O/WASM mostly use default visibility.
- ABI relevance: public headers and explicit template instantiations depend on these macros to produce correct shared-library symbol visibility.

## `sources/llvm-project/clang/include/clang/Support/RISCVVIntrinsicUtils.h`
- Large utility surface for modeling RISC-V vector intrinsic types and intrinsic records: modifiers/enums, `Policy`, `PrototypeDescriptor`, `LMULType`, `RVVType`, `RVVTypeCache`, `RVVIntrinsic`, and compact `RVVIntrinsicRecord`.
- Important mechanics include prototype parsing, cached type synthesis from `(BasicType, LMUL, NF, modifiers)`, builtin/clang-builtin/C type string generation, policy bit encoding, and intrinsic naming/suffix derivation.
- Integration/risk: this header shapes builtin generation and codegen coordination for RVV. Many validity rules are deferred to `RVVType::verifyType`; cache correctness and policy encoding stability are high-value study points.

## `sources/llvm-project/clang/include/clang/Testing/CommandLineArgs.h`
- Testing utility API for producing language-specific command lines, filenames, and target names for unit tests.
- `TestLanguage` enum is macro-generated from `TestLanguage.def` plus `OpenCL`, `OBJC`, and `OBJCXX`; helper functions expose “C or later” / “C++ or later” subsets and cc1/full driver arg vectors.
- Integration role: shared test fixture plumbing across Clang unit tests.

## `sources/llvm-project/clang/include/clang/Testing/TestAST.h`
- Lightweight test-only wrapper for building and owning a parsed Clang AST as a local object, instead of going through production `ASTConsumer` lifetimes.
- `TestInputs` configures code, language, virtual include files, working dir, file name, diagnostics policy, and custom frontend action; `TestAST` exposes `ASTContext`, `Sema`, `SourceManager`, `Preprocessor`, and collected `StoredDiagnostic`s.
- Risk/study note: constructor reports critical setup failures as unit-test failures and may leave empty internals, so users rely on the wrapper’s testing contract rather than normal error handling.

## `sources/llvm-project/clang/include/clang/Testing/TestClangConfig.h`
- Typed end-to-end test configuration object combining `TestLanguage` and target triple, with helpers for language family/version checks and argument emission.
- Most logic is macro-expanded from `TestLanguage.def`, including version ordering (`isCOrLater`, `isCXXOrLater`) and short-string rendering.
- Integration role: safer alternative to raw argv construction for parameterized tests; target-sensitive behavior includes `hasDelayedTemplateParsing()` for MSVC-style targets.

## `sources/llvm-project/clang/include/clang/Testing/TestLanguage.def`
- X-macro table defining supported C/C++ test language modes, compile-flag spellings, and monotonically increasing per-language version indices.
- Provides separate `TESTLANGUAGE_C` and `TESTLANGUAGE_CXX` expansions, enabling callers to build enums or predicates without duplicating the matrix.
- Study note: ordering indices, not numeric standard values alone, drive “or later” checks in generated code.

## `sources/llvm-project/clang/include/clang/Tooling/ASTDiff/ASTDiff.h`
- Public API for AST differencing based on GumTree-style matching; defines change kinds, syntax tree node representation, comparison options, and the `ASTDiff` matcher.
- `Node` stores topology metadata (`Parent`, descendants, depth/height, children) plus `DynTypedNode` and final `ChangeKind`; `SyntaxTree` owns an internal implementation and supports traversal, node value serialization, and source-offset queries.
- Integration/risk: matching policy is configurable through `ComparisonOptions`; public API hides heavy logic in `Impl`, so consumers depend on stable node IDs and mapping semantics rather than algorithm internals.

## `sources/llvm-project/clang/include/clang/Tooling/ASTDiff/ASTDiffInternal.h`
- Minimal internal type support for AST diffing; chiefly defines `NodeId` as a preorder index wrapper with an invalid sentinel.
- `NodeId` supports increment/decrement and iterator-style dereference, so tree APIs can use raw preorder offsets efficiently.
- ABI note: this tiny type underpins indexing across the ASTDiff API, so sentinel semantics matter.

## `sources/llvm-project/clang/include/clang/Tooling/AllTUsExecution.h`
- Declares a `ToolExecutor` that runs actions over all translation units in a compilation database, optionally in parallel.
- `AllTUsToolExecutor` owns `ToolResults`, `ExecutionContext`, overlay virtual files, optional `CommonOptionsParser`, and thread-count settings; `execute` accepts action/adjuster pairs.
- Integration/risk: result keys are expected to deduplicate outputs across TUs, and concurrency is externally configurable via `ExecutorConcurrency` and `Filter`.

## `sources/llvm-project/clang/include/clang/Tooling/ArgumentsAdjusters.h`
- Defines `ArgumentsAdjuster`, a functional transformation over compile command argv plus filename, and factory helpers for common mutations.
- Important adjusters: syntax-only, strip output, strip dependency-file flags, insert extra args at begin/end, strip plugins, and sequential composition via `combineAdjusters`.
- Integration role: shared pre-execution normalization layer for tooling executors and `CommonOptionsParser`.

## `sources/llvm-project/clang/include/clang/Tooling/CommonOptionsParser.h`
- Shared CLI parser for standalone Clang tools: parses common options, locates/loads a compilation database, captures source paths, and builds an `ArgumentsAdjuster` from `--extra-arg*`.
- `create()` returns `Expected<CommonOptionsParser>` instead of exiting; the wrapper also exposes `ArgumentsAdjustingCompilations`, which layers multiple adjusters on an underlying `CompilationDatabase`.
- Risk/study note: constructor/init may rewrite `argc`/`argv` to consume fixed-compilation flags; tools using it should treat argv as mutable input.

## `sources/llvm-project/clang/include/clang/Tooling/CompilationDatabase.h`
- Core abstraction for retrieving compile commands per source file, plus several helpers/wrappers and a `FixedCompilationDatabase` implementation.
- Important pieces: `CompileCommand` data model, authoritative loading/autodetect entry points, default enumerable API, `transferCompileCommand`, and wrappers for inferring missing commands/target+mode/tool path/response-file expansion.
- Integration/risk: tooling correctness depends heavily on command fidelity; heuristic fields and inference wrappers explicitly distinguish guessed from authoritative commands.

## `sources/llvm-project/clang/include/clang/Tooling/CompilationDatabasePluginRegistry.h`
- Plugin interface and LLVM registry alias for custom compilation database providers discovered by `loadFromDirectory`-style flows.
- `CompilationDatabasePlugin` is a single-method interface returning `std::unique_ptr<CompilationDatabase>` from a directory.
- ABI relevance: exported registry template is annotated with `CLANG_TEMPLATE_ABI`, tying this header back to shared-library visibility policy.

## `sources/llvm-project/clang/include/clang/Tooling/Core/Diagnostic.h`
- Defines source-manager-independent diagnostic transport structures for tooling/refactoring across TUs: `FileByteRange`, `DiagnosticMessage`, `Diagnostic`, and `TranslationUnitDiagnostics`.
- `DiagnosticMessage` carries primary text, file/offset, grouped fixes (`StringMap<Replacements>`), and extra ranges; `Diagnostic` adds name, severity, notes, and build directory.
- Integration role: serialization-friendly form consumed by YAML support and tools like clang-tidy/refactoring pipelines.

## `sources/llvm-project/clang/include/clang/Tooling/Core/Replacement.h`
- Central multi-TU editing abstraction: `Range`, `Replacement`, `ReplacementError`, and conflict-aware `Replacements`.
- Key operations are location-independent replacement construction, `Replacements::add` with order-independence/conflict checks, merging/canonicalization, shifted-position computation, bulk apply to `Rewriter` or raw code, and grouping by file.
- Risk/study note: semantics around overlapping deletions, same-offset insertions, and `UINT_MAX` special offsets are subtle and critical for deterministic refactoring behavior.

## `sources/llvm-project/clang/include/clang/Tooling/DependencyScanningTool.h`
- High-level API for dependency scanning workers: makefile deps, P1689 module deps, explicit-build module graphs, and lower-level `computeDependencies`.
- `DependencyScanningTool` wraps a `DependencyScanningWorker`; `CompilerInstanceWithContext` is a stateful helper that normalizes command lines, diagnostics, output options, prebuilt-module attrs, and repeated by-name scans.
- Integration/risk: this is build-system-facing infrastructure. Command-line normalization, `AlreadySeen` module tracking, overlay VFS handling, and source-location offset scaling (`MaxNumOfQueries`) are key correctness points.

## `sources/llvm-project/clang/include/clang/Tooling/DiagnosticsYaml.h`
- YAML mapping traits for `FileByteRange`, `DiagnosticMessage`, `Diagnostic`, and `TranslationUnitDiagnostics`.
- Serialization flattens `DiagnosticMessage::Fix` into a vector of `Replacement`s and rebuilds the grouped map while deserializing; conflicts are reported to `llvm::errs()`.
- Risk note: conflict handling is explicitly “FIXME” quality, so deserializing overlapping fixes is lossy/error-prone.

## `sources/llvm-project/clang/include/clang/Tooling/Execution.h`
- Framework for running frontend actions under pluggable executors, with result reporting decoupled from execution strategy.
- Defines `ToolResults`/`InMemoryToolResults`, `ExecutionContext`, `ToolExecutor`, `ToolExecutorPlugin`, and executor creation from command-line args; convenience `execute` overloads reduce boilerplate.
- Integration role: common substrate for standalone and large-scale tooling execution; result transport is intentionally string key/value to support deduplication and external storage.

## `sources/llvm-project/clang/include/clang/Tooling/FileMatchTrie.h`
- Trie-based matcher for mapping an arbitrary file path to an equivalent entry in a compilation database despite symlinks and differing path prefixes.
- Uses a pluggable `PathComparator` and searches by longest matching suffix, then verifies equivalence; ambiguity and no-match cases both return empty results, with errors only for ambiguity.
- Study note: correctness depends on comparator behavior, not just string trie structure.

## `sources/llvm-project/clang/include/clang/Tooling/FixIt.h`
- Small templated utility layer for creating `FixItHint`s from AST nodes/source ranges and extracting exact source text.
- Core helpers are `getText`, `createRemoval`, and two `createReplacement` overloads; internal overload set normalizes `SourceRange`, `SourceLocation`, and arbitrary node inputs.
- Integration role: convenience API for diagnostics/refactorings that stay within one TU and do not need `Replacement` bookkeeping.

## `sources/llvm-project/clang/include/clang/Tooling/Inclusions/HeaderAnalysis.h`
- Declares utilities for reasoning about include/header properties: self-containedness, presence of `#import`, and IWYU pragma parsing.
- `isSelfContainedHeader` depends on `FileEntryRef`, `SourceManager`, and `HeaderSearch`; `parseIWYUPragma` intentionally consumes raw null-terminated text instead of `StringRef`.
- Risk/study note: self-containedness may scan source heuristically for “don’t include me” patterns, so this is not a trivial metadata query.

## `sources/llvm-project/clang/include/clang/Tooling/Inclusions/HeaderIncludes.h`
- Main include-editing utility: computes insertion/removal replacements for `#include`/`#import` directives while respecting style/category rules.
- `IncludeCategoryManager` assigns include priorities and recognizes main headers; `HeaderIncludes` parses existing directives, tracks category blocks and insertion bounds, and exposes `insert`/`remove`.
- Integration/risk: insertion deliberately avoids code regions outside leading include blocks and may need to add a C++20 global module fragment declaration. Category bookkeeping and “exact spelling” duplicate checks are the main study points.

## `sources/llvm-project/clang/include/clang/Tooling/Inclusions/IncludeStyle.h`
- Data model for include sorting/grouping policy used by tooling and formatting integrations.
- Important configuration fields are `IncludeBlocks`, regex-based `IncludeCategories`, `IncludeIsMainRegex`, `IncludeIsMainSourceRegex`, and `MainIncludeChar`; YAML traits are declared for config ingestion.
- ABI/config note: this header is effectively schema for include-style config, so field stability and enum spellings matter to serialized configs.

## `sources/llvm-project/clang/include/clang/Tooling/Inclusions/StandardLibrary.h`
- Lightweight indexed database interface for standard-library headers and top-level symbols, plus a `Recognizer` that maps decls back to indexed stdlib symbols.
- `Header` and `Symbol` are table-backed handles with language partitioning (`Lang::C` vs `Lang::CXX`); consumers can query preferred headers and alternate headers.
- Integration/risk: symbols are limited to indexed top-level declarations, not macros or arbitrary nested entities; `Recognizer` caches namespace symbol maps by `DeclContext*`.

## `sources/llvm-project/clang/include/clang/Tooling/JSONCompilationDatabase.h`
- JSON/YAML-backed compilation database implementation for `compile_commands.json`.
- Supports loading from file/buffer, GNU/Windows/autodetected command-line syntax, indexing by file, full command enumeration, and file matching via `FileMatchTrie`; internal storage keeps YAML scalar nodes alive via the owning `MemoryBuffer`/`yaml::Stream`.
- Risk/study note: returned commands depend on path matching and parser interpretation of `command` vs `arguments`; absolute-path/symlink caveats are called out in the API comment.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring.h`
- Refactoring-oriented wrapper over `ClangTool` that accumulates multi-file `Replacements` and can apply/save them.
- `RefactoringTool` exposes the replacement map, `runAndSave`, and `applyAllReplacements`; free `formatAndApplyAllReplacements` combines application with formatting cleanup.
- Integration role: bridge between frontend-action execution and persistent source rewrites.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/ASTSelection.h`
- Defines AST-backed selection modeling for editor/refactoring operations: `SourceSelectionKind`, `SelectedASTNode`, `findSelectedASTNodes`, and `CodeRangeASTSelection`.
- `CodeRangeASTSelection` models a contiguous selection of statements within one body and provides parent hierarchy plus helpers like `isInFunctionLikeBodyOfCode()` and nearest function-like parent lookup.
- Risk/study note: returned selections reference the original `SelectedASTNode` tree and must not outlive it.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/AtomicChange.h`
- Groups related edits as an all-or-nothing refactoring unit: keying, replacements, header insertions/removals, metadata, YAML conversion, and error marking.
- Important APIs are `replace`, `insert` (with insertion-order conflict handling), `addHeader`, `removeHeader`, and `applyAtomicChanges`; `ApplyChangesSpec` controls cleanup and formatting policy.
- Integration/risk: `AtomicChange` is the transport unit for many refactoring rules. Conflict handling delegates to `Replacements`, while metadata is deliberately non-semantic and ignored during source application.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Extract/Extract.h`
- Declares the “Extract Function” refactoring rule as a `SourceChangeRefactoringRule`.
- `initiate` takes a `CodeRangeASTSelection` and optional function name, defaulting to `"extracted"`; `createSourceReplacements` is the private execution hook.
- Risk/study note: the header explicitly leaves name-collision handling as a FIXME.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Extract/SourceExtraction.h`
- Small helper API for semicolon handling during extraction refactorings.
- `ExtractionSemicolonPolicy::compute` decides whether semicolons are needed in the extracted function and/or original function, based on a `Stmt`, extracted range, source manager, and language options.
- Integration role: isolates a syntax-sensitive edge case from the larger extraction implementation.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Lookup.h`
- Declares a helper for namespace-qualification rewriting during refactoring.
- `replaceNestedName` emulates enough lookup to replace one nested-name specifier with another while minimizing added qualification; it explicitly does not do full C++ lookup or ADL.
- Risk note: since lookup is partial by design, callers should treat it as a textual/semantic heuristic, not a complete name-resolution engine.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RecursiveSymbolVisitor.h`
- CRTP wrapper around `RecursiveASTVisitor` that reports occurrences of named symbols across declarations, expressions, type locations, qualifiers, and designated initializers.
- Override point is `visitSymbolOccurrence(const NamedDecl*, ArrayRef<SourceRange>)`; built-in traversal covers constructors, decl refs, member refs, offsetof fields, template parms/specs, typedefs, namespace qualifiers, and field designators.
- Study note: source ranges are token-based via `Lexer::getLocForEndOfToken`, so macro/lexing behavior is central to accurate rename-like tooling.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringAction.h`
- Abstract umbrella for a user-visible refactoring command that groups one or more related refactoring rules.
- `getCommand`, `getDescription`, and `createActionRules` define the action surface; `createActiveActionRules` materializes the rule set, and `createRefactoringActions()` enumerates all available actions.
- Integration role: separates UI/command identity from concrete rule implementations.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringActionRule.h`
- Base interfaces for refactoring rules and their richer wrappers.
- `RefactoringActionRuleBase` defines invocation against a `RefactoringResultConsumer`; `RefactoringActionRule` adds selection-requirement reporting and option visitation for initiation-time tooling/UI.
- Study note: the commented-out static `describe()` hint shows description is rule-type-specific, not purely virtual in the base.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringActionRuleRequirements.h`
- Declares the requirement system that gates whether a refactoring rule can be initiated and what constructor arguments it receives.
- Built-in requirements cover source selection (`SourceRangeSelectionRequirement`, `ASTSelectionRequirement`, `CodeRangeASTSelectionRequirement`) and option extraction via `OptionRequirement<OptionType>`.
- Integration/risk: each requirement returns `Expected<T>` and can produce `DiagnosticError`s through `RefactoringRuleContext`; this is the main rule-selection contract.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringActionRules.h`
- Public helpers for constructing rule wrappers from rule types plus requirements, and base classes for common result kinds.
- `createRefactoringActionRule` is the templated factory; `SourceChangeRefactoringRule` and `FindSymbolOccurrencesRefactoringRule` adapt typed result methods to `RefactoringResultConsumer`.
- Integration role: shared glue that keeps rule implementations focused on typed outputs instead of initiation mechanics.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringActionRulesInternal.h`
- Internal template machinery behind `createRefactoringActionRule`.
- Handles evaluation of all requirements, first-error extraction, option visitation, type-trait checks (`HasBaseOf`, `AreBaseOf`), construction of the concrete rule via `RuleType::initiate`, and final invocation.
- Study note: requirement evaluation results are moved out of `Expected<>` into the rule constructor, so rule `initiate` signatures must align exactly with requirement result types.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringDiagnostic.h`
- Thin forwarding header that exposes refactoring diagnostics by including `clang/Basic/DiagnosticRefactoring.h`.
- No logic here; it exists to keep refactoring-layer includes stable.
- Integration role is purely organizational.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringOption.h`
- Base interface for user-supplied refactoring options, with name/description/requiredness and visitor dispatch.
- `createRefactoringOption<OptionType>()` returns shared ownership because one option instance may be referenced by multiple requirements in the same action.
- Study note: the framework relies on visitor-based type erasure rather than virtual typed getters.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringOptionVisitor.h`
- Declares the visitor interface for option value types and a trait that validates whether a type is supported by the visitor.
- Currently the only explicit supported payload is `std::optional<std::string>`, and `traits::IsValidOptionType<T>` checks for a matching `visit` overload.
- Risk note: adding new option value types requires updating this visitor interface first.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringOptions.h`
- Provides concrete optional/required option templates built on `RefactoringOption`.
- `OptionalRefactoringOption<T>` stores `std::optional<T>` and dispatches through the visitor; `RequiredRefactoringOption<T>` tightens the getter and `isRequired()`.
- Integration role: reusable typed storage layer for `OptionRequirement`.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringResultConsumer.h`
- Result sink interface for all refactoring actions.
- Consumers must handle `llvm::Error`; optional typed handlers exist for `AtomicChanges` and `SymbolOccurrences`, with unsupported result kinds defaulting to a generated `StringError`.
- Study note: this makes result-type support explicit at the consumer boundary.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringRuleContext.h`
- Shared execution context passed to refactoring rules: source manager, optional source selection, optional AST context, and cached AST selection storage.
- Also provides `createDiagnosticError` helpers that build `DiagnosticError` payloads using a local `PartialDiagnostic` allocator.
- Integration/risk: errors created from the context should not outlive it, and AST-dependent requirements must check `hasASTContext()` before use.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/RenamingAction.h`
- Declares rename execution helpers and refactoring rules for local/qualified renames plus bulk USR-driven renaming.
- Key pieces: `RenamingAction`, `RenameOccurrences`, `QualifiedRenameRule`, `createRenameReplacements`, and `QualifiedRenamingAction`; results are expressed as `AtomicChange`s or file-to-`Replacements` maps.
- Integration/risk: rename paths rely on `NamedDecl` identity and symbol-occurrence discovery elsewhere; rule initiation returns `Expected<>`, so failure modes are first-class.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/SymbolName.h`
- Minimal wrapper for a symbol’s replacement name, modeled as one or more string pieces.
- Current constructor enforces a non-empty single piece, while comments explain the multi-piece design for Objective-C selectors.
- Study note: the type is intentionally future-proofed for multi-range/multi-piece renames even though the visible constructor is simple.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/SymbolOccurrences.h`
- Defines renameable source occurrences as one or more `SourceRange`s plus an occurrence kind.
- Only `MatchingSymbol` is exposed here; the constructor stores either a single inline range or a heap array for multiple ranges, supporting constructs like Objective-C selectors.
- Risk note: comments explicitly acknowledge macro-argument renames can over-rename semantically distinct expansions.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/USRFinder.h`
- Declares lookup helpers for mapping source locations or qualified names to `NamedDecl`s and deriving USRs from declarations.
- Important APIs are `getNamedDeclAt`, `getNamedDeclFor`, and `getUSRForDecl`.
- Integration role: foundational discovery layer for rename/refactoring tools that operate by USR.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/USRFindingAction.h`
- Declares the action that finds all relevant USRs for selected source offsets or qualified names.
- Includes canonicalization helpers (`getCanonicalSymbolDeclaration`, `getUSRsForDeclaration`) and `USRFindingAction`, which stores resulting spelling names, grouped USR lists, and an error flag.
- Study note: constructor accepts a `Force` flag, suggesting callers can override some normal failure conditions.

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/USRLocFinder.h`
- Declares APIs for turning USRs into rename edits or symbol occurrences within a translation unit.
- `createRenameAtomicChanges` returns concrete edits for a new name; `getOccurrencesOfUSRs` returns `SymbolOccurrences` for interactive or staged rename flows.
- Integration role: TU-local bridge between USR identity and source-edit generation.

## `sources/llvm-project/clang/include/clang/Tooling/RefactoringCallbacks.h`
- Matcher-based refactoring convenience layer for ASTMatcher users.
- `RefactoringCallback` accumulates `Replacements`; `ASTMatchRefactorer` wires callbacks into a `MatchFinder` and file-grouped output map; built-in callbacks support text/template/stmt replacement and if-body extraction.
- Risk/study note: these are structurally simple but depend on correct source extraction and bound-node IDs from matcher results.

## `sources/llvm-project/clang/include/clang/Tooling/ReplacementsYaml.h`
- YAML mapping traits for serializing/deserializing `Replacement` and `TranslationUnitReplacements`.
- Uses a normalization helper because `Replacement` exposes getters rather than mutable fields.
- Integration role: stable interchange format for tooling edits, reused by higher-level YAML diagnostics/change formats.
